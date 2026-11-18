# Persistenza XML

Il progetto utilizza XML per due esigenze distinte:

- **contenuti di gioco**, caricati in sola lettura all'avvio tramite **SAX**;
- **salvataggi delle partite**, letti e scritti tramite **DOM**, con estrazione dei dati riepilogativi tramite **XPath**.

Prima di essere elaborati, entrambi i tipi di documento vengono validati mediante uno schema **XSD**. La gestione è concentrata nel package `persistence.xml` e si basa sulle API XML standard del JDK (`javax.xml`).

Questa separazione permette di mantenere i contenuti di gioco indipendenti dallo stato delle singole partite e di verificare la correttezza dei file XML prima di utilizzarli.

## Contenuti di gioco

I dati statici del gioco sono distribuiti in quattro file XML, validati attraverso uno schema comune.

| File | Contenuto |
| --- | --- |
| `content/hazards.xml` | Modelli dei pericoli |
| `content/items.xml` | Dotazioni ed elementi consumabili |
| `content/traits.xml` | Tratti dei capi-equipaggio |
| `content/shift.xml` | Chiamate e fasi della notte |
| `schema/content.xsd` | Schema XSD condiviso dai quattro file |

### Caricamento del catalogo

`XmlContentCatalog` implementa l'interfaccia `ContentCatalog` e coordina il caricamento dei contenuti. La procedura segue un ordine preciso:

1. **Lettura delle risorse:** i file vengono recuperati dal classpath. Per primi vengono caricati pericoli, oggetti e tratti; successivamente viene letto il turno, che può fare riferimento agli elementi già caricati.
2. **Validazione XSD:** ogni documento viene verificato rispetto a `content.xsd` tramite `XmlSchemaValidator`.
3. **Parsing SAX:** un handler SAX riceve gli eventi generati durante la lettura e li converte negli oggetti corrispondenti del modello.
4. **Indicizzazione:** gli oggetti ottenuti vengono conservati in `HashMap`, utilizzando il rispettivo id come chiave.

### Perché SAX

I contenuti di gioco sono dati statici: vengono letti una sola volta durante l'avvio e non vengono modificati nel corso della partita. SAX è adatto a questo scenario perché elabora il documento in sequenza, attraverso eventi, senza dover costruire in memoria l'intero albero XML.

### Validazione e riferimenti

Lo schema XSD verifica la struttura dei documenti e i vincoli dichiarati: tipi di dato, valori ammessi per enti e tipi di intervento, slot delle dotazioni, orari nel formato `HH:MM` e valori numerici positivi.

La validazione strutturale non è però sufficiente a garantire che tutti i riferimenti tra i contenuti siano corretti. Per questo il catalogo esegue anche controlli aggiuntivi sugli id richiamati: ad esempio, verifica che il valore indicato nell'attributo `ref` di un elemento `<hazard>` associato a una chiamata corrisponda a un pericolo effettivamente presente nel catalogo.

Gli errori di caricamento, parsing o validazione vengono ricondotti a una `PersistenceException`, con un messaggio che permette di individuare il file coinvolto.

## Salvataggi delle partite

La persistenza delle partite è affidata a `XmlGameRepository`, che implementa l'interfaccia `GameRepository`.

Le principali regole di gestione sono:

- **Posizione:** viene creato un file `<slot>.xml` per ogni slot, nella directory `~/.rpg125885/saves/`.
- **Nome dello slot:** sono ammessi da 1 a 40 caratteri, scelti tra lettere, cifre, spazi, `_` e `-`. Il nome viene utilizzato per costruire il nome del file; gli altri caratteri vengono quindi rifiutati.
- **Momento del salvataggio:** il salvataggio è consentito esclusivamente tra una fase e l'altra. Il controllo viene effettuato da `GameService.saveGame`.
- **Validazione:** i documenti vengono verificati tramite `savegame.xsd`, sia prima della scrittura sia dopo la lettura.

### Scrittura con DOM

`GameStateXmlWriter` costruisce il documento XML utilizzando DOM e successivamente lo serializza su file.

Il salvataggio contiene i dati necessari a ricostruire la partita, evitando di memorizzare informazioni che possono essere calcolate nuovamente.

| Sezione | Dati persistiti |
| --- | --- |
| **Unità** | Nominativo, capo-equipaggio, tipo, tratto, livello, esperienza, Resistenza e Risorse attuali, fase fino a cui l'unità è occupata e dotazioni |
| **Inventario** | Quantità disponibili per ciascun elemento |
| **Avanzamento** | Turno, fase, Indice di Crisi e indicazione dell'eventuale utilizzo dell'elisoccorso |
| **Registro chiamate** | Chiamate affrontate e relativo esito, con le unità coinvolte quando previsto |

Le statistiche effettive e le manovre disponibili **non vengono salvate**: sono ricostruite a partire dal tipo di unità, dal livello, dal tratto e dalle dotazioni equipaggiate. In questo modo il file conserva lo stato essenziale, senza duplicare dati derivabili.

#### Esempio di salvataggio

L'esempio seguente mostra la struttura generale di un file. Le unità e le registrazioni aggiuntive sono omesse per brevità.

```xml
<savegame version="1" savedAt="2026-11-18T23:41:05">
  <fleet name="Notte di prova">
    <unit callsign="Autopompa serbatoio 1" crewLeader="Rossi" type="fire_engine"
          trait="veteran" level="2" experience="64" endurance="98" resources="11" busyUntil="3">
      <gear slot="HEAD" item="helmet"/>
    </unit>
    <!-- altre unità -->
    <inventory>
      <entry item="energy_bar" qty="3"/>
      <entry item="extinguisher" qty="2"/>
    </inventory>
  </fleet>
  <progress shift="red_shift" phase="2" crisis="14" airAmbulanceUsed="false"/>
  <log>
    <record scenario="via_tigli_gas" outcome="RESOLVED">
      <unit name="Autopompa serbatoio 1"/>
    </record>
    <record scenario="via_roma_crash" outcome="IGNORED"/>
  </log>
</savegame>
```

### Lettura con DOM

`GameStateXmlReader` legge il documento XML già validato e ricostruisce il corrispondente `GameState`.

Durante la ricostruzione:

- risolve gli id di tipi di mezzo, tratti, oggetti e turno attraverso i cataloghi;
- ripristina lo stato di ogni unità utilizzando la sua interfaccia pubblica, impostando livelli, esperienza, dotazioni e contatori;
- ricompone le altre informazioni necessarie a riprendere la partita.

Se il file contiene un id sconosciuto o un valore non accettato dal modello, la lettura produce una `PersistenceException`. In questo modo un salvataggio alterato o non coerente non viene trasformato silenziosamente in una partita con uno stato non valido.

### Elenco degli slot con XPath

Il metodo `listSlots()` restituisce le informazioni riepilogative degli slot senza dover ricostruire ogni partita.

Per ciascun salvataggio vengono recuperati:

- nome della flotta;
- data del salvataggio;
- fase corrente;
- Indice di Crisi;
- numero di unità.

Questi valori vengono estratti direttamente dagli attributi XML tramite espressioni XPath, ad esempio:

| Informazione | Espressione XPath |
| --- | --- |
| Nome della flotta | `/savegame/fleet/@name` |
| Data del salvataggio | `/savegame/@savedAt` |
| Fase corrente | `/savegame/progress/@phase` |

Gli slot danneggiati vengono ignorati durante la costruzione dell'elenco. I salvataggi validi sono ordinati dal più recente al meno recente.

## Gestione degli errori e integrazione con la UI

La gestione degli errori di persistenza è centralizzata:

- gli errori di I/O, parsing e validazione vengono convertiti in `PersistenceException`, un'eccezione controllata con un messaggio comprensibile;
- la UI mostra il messaggio tramite `SceneNavigator.showError`, senza interrompere l'esecuzione del gioco;
- le operazioni di lettura e scrittura vengono eseguite in background tramite `BackgroundTasks`, evitando di bloccare il thread JavaFX.

La persistenza XML rimane così separata dalla logica di presentazione: il livello di persistenza si occupa dei documenti e della ricostruzione dello stato, mentre la UI riceve gli eventuali errori attraverso i meccanismi previsti dall'applicazione.
