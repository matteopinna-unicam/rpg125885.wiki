<html>
<body>
<!--StartFragment--><h1><span>Contenuti di gioco</span></h1><p><span>Questa pagina descrive i contenuti presenti in </span><strong><span>Il Turno Rosso</span></strong><span>: mezzi di soccorso, manovre, tratti caratteriali, oggetti, pericoli e chiamate della notte.</span></p><p><span>Il progetto distingue tra componenti comportamentali e dati di gioco:</span></p><ul><li><p><strong><span>Mezzi e manovre:</span></strong><span> implementati tramite classi Java nel package </span><code><span>model.fleet</span></code><span>, poiché ogni tipo di mezzo possiede caratteristiche e comportamenti specifici.</span></p></li><li><p><strong><span>Tratti, oggetti, pericoli e chiamate:</span></strong><span> definiti attraverso file XML nella directory </span><code><span>src/main/resources/content/</span></code><span>.</span></p></li></ul><p><span>Questa separazione permette di modificare e ampliare buona parte dei contenuti di gioco senza dover ricompilare il codice sorgente. Per maggiori informazioni si rimanda alla pagina </span><a href="Persistenza-XML"><span>Persistenza XML</span></a><span>.</span></p><div><hr></div><h2><span>1. Mezzi di soccorso</span></h2><p><span>La flotta comprende mezzi appartenenti a tre enti: Vigili del Fuoco, 118 e Polizia.</span></p><p><span>Ogni mezzo possiede un costo in punti budget, un tipo principale di intervento e un insieme di statistiche base.</span></p><p><span>Le statistiche sono riportate nel seguente ordine:</span></p><p><strong><span>Resistenza / Risorse / Tecnica / Medicina / Coordinamento / Sangue freddo / Prontezza</span></strong></p>
Mezzo | Ente | Costo | Tipo principale | Statistiche base
-- | -- | -- | -- | --
Autopompa serbatoio | Vigili del Fuoco | 3 | Tecnico | 120 / 20 / 14 / 3 / 5 / 11 / 5
Autoscala | Vigili del Fuoco | 3 | Tecnico | 100 / 25 / 12 / 2 / 4 / 9 / 3
Ambulanza | 118 | 2 | Sanitario | 90 / 30 / 4 / 12 / 7 / 7 / 7
Automedica | 118 | 3 | Sanitario | 70 / 35 / 3 / 17 / 6 / 8 / 9
Pattuglia | Polizia | 2 | Coordinamento | 85 / 25 / 6 / 4 / 15 / 9 / 10
Elisoccorso | 118 | Non acquistabile | Sanitario | 80 / 40 / 5 / 16 / 8 / 10 / 12

<h3><span>5.2 Chiamata finale: Black-out all'ospedale</span></h3><p><span>La fase delle 06:00 rappresenta l'ultima e più impegnativa emergenza della notte.</span></p><p><span>La chiamata </span><strong><span>Black-out all'ospedale</span></strong><span> introduce tre pericoli contemporaneamente:</span></p><ol start="1"><li><p><strong><span>Generatore in avaria</span></strong></p></li><li><p><strong><span>Reparto da evacuare</span></strong></p></li><li><p><strong><span>Pazienti critici</span></strong></p></li></ol><p><span>La chiamata dispone di </span><strong><span>10 round</span></strong><span> e consente di assegnare fino a </span><strong><span>4 unità</span></strong><span>, rispetto alle 3 previste nelle fasi ordinarie.</span></p><p><span>Per vincere la partita è necessario risolvere tutte le chiamate della fase finale e mantenere l'Indice di Crisi al di sotto di 100.</span></p><div><hr></div><h2><span>6. Organizzazione dei contenuti</span></h2><p><span>I dati relativi a tratti, oggetti, pericoli e chiamate sono conservati in file XML all'interno di:</span></p><pre><code><span>src/main/resources/content/</span></code></pre><p><span>Questa organizzazione separa i dati di gioco dalla logica applicativa, permettendo di intervenire sui contenuti senza modificare le classi Java responsabili del loro utilizzo.</span></p><p><span>I mezzi e le relative manovre rimangono invece implementati nel codice, nel package </span><code><span>model.fleet</span></code><span>, perché rappresentano componenti dotati di comportamenti specifici.</span></p><p><span>Per approfondire il caricamento, la validazione e la gestione dei contenuti si rimanda alla pagina </span><a href="Persistenza-XML"><span>Persistenza XML</span></a><span>.</span></p><!--EndFragment-->
</body>
</html># Contenuti di gioco

Questa pagina descrive i contenuti presenti in **Il Turno Rosso**: mezzi di soccorso, manovre, tratti caratteriali, oggetti, pericoli e chiamate della notte.

Il progetto distingue tra componenti comportamentali e dati di gioco:

- **Mezzi e manovre:** implementati tramite classi Java nel package `model.fleet`, poiché ogni tipo di mezzo possiede caratteristiche e comportamenti specifici.
- **Tratti, oggetti, pericoli e chiamate:** definiti attraverso file XML nella directory `src/main/resources/content/`.

Questa separazione permette di modificare e ampliare buona parte dei contenuti di gioco senza dover ricompilare il codice sorgente. Per maggiori informazioni si rimanda alla pagina [[Persistenza XML](https://github.com/matteopinna-unicam/rpg125885/wiki/Persistenza-XML)](Persistenza-XML).

---

## 1. Mezzi di soccorso

La flotta comprende mezzi appartenenti a tre enti: Vigili del Fuoco, 118 e Polizia.

Ogni mezzo possiede un costo in punti budget, un tipo principale di intervento e un insieme di statistiche base.

Le statistiche sono riportate nel seguente ordine:

**Resistenza / Risorse / Tecnica / Medicina / Coordinamento / Sangue freddo / Prontezza**

| Mezzo | Ente | Costo | Tipo principale | Statistiche base |
|---|---|---:|---|---|
| Autopompa serbatoio | Vigili del Fuoco | 3 | Tecnico | 120 / 20 / 14 / 3 / 5 / 11 / 5 |
| Autoscala | Vigili del Fuoco | 3 | Tecnico | 100 / 25 / 12 / 2 / 4 / 9 / 3 |
| Ambulanza | 118 | 2 | Sanitario | 90 / 30 / 4 / 12 / 7 / 7 / 7 |
| Automedica | 118 | 3 | Sanitario | 70 / 35 / 3 / 17 / 6 / 8 / 9 |
| Pattuglia | Polizia | 2 | Coordinamento | 85 / 25 / 6 / 4 / 15 / 9 / 10 |
| Elisoccorso | 118 | Non acquistabile | Sanitario | 80 / 40 / 5 / 16 / 8 / 10 / 12 |

### 1.1 Elisoccorso

L'**Elisoccorso** è un'unità speciale che non può essere acquistata durante la composizione iniziale della flotta.

Viene ottenuto come premio della chiamata **Sottopasso allagato** e presenta alcune limitazioni:

- Non acquisisce esperienza e non aumenta di livello.
- Può essere impiegato una sola volta durante la notte.
- Dispone di manovre specifiche, differenti da quelle degli altri mezzi.

### 1.2 Manovre

Ogni mezzo dispone di manovre specifiche, che riflettono il suo ruolo operativo.

Le manovre consumano Risorse e possono avere effetti su un singolo pericolo, su tutti i pericoli oppure sulle unità della squadra.

Le manovre avanzate si sbloccano al raggiungimento del **livello 3**.

Nella tabella seguente, per ogni manovra sono indicati:

- **Costo:** quantità di Risorse necessarie.
- **Bersaglio:** pericolo o unità interessati.
- **Potenza:** valore utilizzato nel calcolo dell'effetto.

| Mezzo | Manovre iniziali | Manovra avanzata (livello 3) |
|---|---|---|
| **Autopompa serbatoio** | Spegnimento (4, un pericolo, 1,6); Raffreddamento (7, tutti i pericoli, 0,9) | Messa in sicurezza (6, un pericolo, 1,2, ignora le resistenze) |
| **Autoscala** | Soccorso in quota (5, un pericolo, 0,8; 2,0 in quota); Illuminazione scena (5, tutte le unità al riparo) | Evacuazione dall'alto (9, tutti i pericoli, 1,0; 1,5 in quota) |
| **Ambulanza** | Stabilizzazione (5, un pericolo, 1,5); Supporto (5, un'unità, Resistenza 1,2) | Defusing (10, tutte le unità, Resistenza 0,7) |
| **Automedica** | Manovre avanzate (7, un pericolo, 2,0); Supporto avanzato (7, un'unità, Resistenza 1,6) | Coordinamento sanitario (10, tutti i pericoli, 1,0) |
| **Pattuglia** | Gestione folla (4, un pericolo, 1,5); Cordone di sicurezza (5, tutte le unità al riparo) | Cambio turno (8, tutte le unità, Risorse 1,0) |
| **Elisoccorso** | Recupero aereo (6, un pericolo, 2,2); Supporto (10, tutte le unità, Resistenza 1,5) | — |

Indipendentemente dal mezzo, ogni unità può sempre utilizzare due azioni aggiuntive:

- **Intervieni:** azione gratuita con potenza 1,0, che utilizza il tipo di intervento principale del mezzo.
- **Al riparo:** azione gratuita che dimezza lo stress subito fino al turno successivo dell'unità.

---

## 2. Tratti caratteriali (`traits.xml`)

Ogni capo-equipaggio possiede un tratto caratteriale che modifica le caratteristiche o le capacità dell'unità.

I tratti possono influenzare direttamente le statistiche oppure applicare moltiplicatori all'esperienza e agli effetti di recupero.

| Tratto | Effetto |
|---|---|
| Veterano | Sangue freddo +2 |
| Empatico | Recuperi ×1,2 |
| Novellino | Esperienza ×1,2 |
| Metodico | Tecnica +2 |
| Riflessi pronti | Prontezza +2 |
| Leader nato | Coordinamento +2 |

I bonus dei tratti vengono applicati alle statistiche o agli effetti previsti durante i rispettivi calcoli.

---

## 3. Oggetti (`items.xml`)

Gli oggetti sono suddivisi in due categorie: **dotazioni** e **consumabili**.

### 3.1 Dotazioni

Le dotazioni modificano le statistiche delle unità e possono essere equipaggiate negli appositi slot.

Ogni unità dispone di tre slot:

- Testa
- Corpo
- Attrezzo

Quando una dotazione viene equipaggiata, i suoi bonus vengono sommati alle statistiche effettive dell'unità. Se lo slot è già occupato, la dotazione precedente viene restituita all'inventario.

| Dotazione | Slot | Bonus |
|---|---|---|
| Casco rinforzato | Testa | Sangue freddo +2 |
| Torcia frontale | Testa | Tecnica +2, Sangue freddo +1 |
| Giacca ad alta visibilità | Corpo | Coordinamento +2, Sangue freddo +2 |
| Radio digitale | Attrezzo | Coordinamento +3, Prontezza +1 |
| Zaino sanitario | Attrezzo | Medicina +3, Risorse +5 |
| Kit attrezzi | Attrezzo | Tecnica +4 |

### 3.2 Consumabili

I consumabili vengono utilizzati durante gli interventi e producono effetti immediati.

Possono ridurre la gravità dei pericoli oppure ripristinare le risorse delle unità.

| Consumabile | Effetto |
|---|---|
| Bombola di schiuma | Gravità di un pericolo −20 |
| Estintore | Gravità di un pericolo −25 |
| Defibrillatore (DAE) | Gravità di un pericolo −35 |
| Barretta energetica | Un'unità recupera 30 di Resistenza |
| Kit di ripristino | Un'unità recupera 15 di Risorse |
| Kit di scorta | Un'unità recupera 10 di Risorse |

---

## 4. Pericoli (`hazards.xml`)

I pericoli rappresentano le situazioni critiche che le unità devono affrontare durante gli interventi.

Ogni pericolo possiede una gravità iniziale, un comportamento e alcune caratteristiche aggiuntive che ne determinano la difficoltà.

| Pericolo | Gravità iniziale | Comportamento | In quota |
|---|---:|---|---|
| Fuga di gas | 60 | In crescita | No |
| Incendio in appartamento al 4° piano | 80 | In crescita | Sì |
| Arresto cardiaco | 45 | Costante | No |
| Veicolo incidentato | 70 | Costante | No |
| Allagamento | 90 | In crescita | No |
| Persone isolate sul tetto | 60 | Costante | Sì |
| Folla in panico | 80 | Diffuso | No |
| Viabilità bloccata | 55 | In crescita | No |
| Albero sulla carreggiata | 50 | Costante | No |
| Generatore in avaria | 150 | In crescita | No |
| Reparto da evacuare | 130 | Diffuso | Sì |
| Pazienti critici | 120 | Costante | No |

### 4.1 Comportamenti

I pericoli possono adottare tre comportamenti differenti:

| Comportamento | Descrizione |
|---|---|
| **Costante (`steady`)** | Infligge stress all'unità con meno Resistenza. |
| **In crescita (`escalating`)** | Se non viene affrontato nel round precedente, aumenta la propria gravità. Altrimenti infligge stress a un'unità casuale. |
| **Diffuso (`spreading`)** | Infligge stress a tutte le unità contemporaneamente. |

### 4.2 Altre caratteristiche

Oltre alla gravità e al comportamento, ogni pericolo dispone di:

- **Ritmo:** determina la sua iniziativa durante gli interventi.
- **Stress:** quantità di stress che infligge alle unità.
- **Aggravamento:** valore utilizzato dai pericoli con comportamento in crescita.
- **Esperienza:** quantità di esperienza assegnata quando il pericolo viene risolto.
- **Modificatori di intervento:** moltiplicatori specifici per gli interventi tecnici, sanitari e di coordinamento.

Questi parametri permettono di differenziare i pericoli in base alla loro natura e alle strategie necessarie per affrontarli.

---

## 5. Chiamate della notte (`shift.xml`)

Le chiamate rappresentano le emergenze che si verificano durante la notte.

Ogni chiamata è associata a una fase oraria, presenta specifici requisiti operativi e può assegnare un premio al termine dell'intervento.

I premi possono consistere in consumabili, dotazioni oppure unità di rinforzo.

### 5.1 Sequenza delle chiamate

| Ora | Chiamata | Requisiti | Premio |
|---|---|---|---|
| 22:00 | Odore di gas in condominio | 1 VVF | Casco rinforzato |
| 22:00 | Scontro frontale in via Roma | 1 × 118, 1 Polizia | 2 barrette energetiche |
| 23:00 | Incendio al quarto piano | 1 VVF, Autoscala | 2 estintori |
| 23:00 | Malore in casa | 1 × 118 | Defibrillatore |
| 00:00 | Sottopasso allagato | 1 VVF, 1 Polizia | Elisoccorso |
| 00:00 | Albero caduto sulla circonvallazione | 1 Polizia | Torcia frontale |
| 01:00 | Folla in panico all'uscita del concerto | 1 Polizia, 1 × 118 | Giacca ad alta visibilità |
| 01:00 | Persone isolate sul tetto | 1 VVF, Autoscala | Ambulanza di rinforzo |
| 02:00 | *Sosta in base* | — | — |
| 03:00 | Tamponamento a catena in tangenziale | 1 × 118, 1 Polizia, 1 VVF | Radio digitale |
| 03:00 | Incendio in un magazzino | 2 VVF | Kit attrezzi |
| 03:00 | Allarme in casa di riposo | 1 × 118 | Kit di ripristino |
| 04:00 | Fuga di gas vicino alla scuola | 1 VVF, 1 Polizia | Bombola di schiuma |
| 04:00 | Mezzo pesante ribaltato | 1 × 118, 1 VVF | 2 barrette energetiche |
| 05:00 | Esondazione del torrente | 1 VVF, 1 Polizia, Autoscala | Giacca ad alta visibilità |
| 05:00 | Viabilità bloccata dal maltempo | 1 Polizia | Kit di ripristino |
| 06:00 | **Black-out all'ospedale** | 1 VVF, 1 × 118, 1 Polizia | — |

### 5.2 Chiamata finale: Black-out all'ospedale

La fase delle 06:00 rappresenta l'ultima e più impegnativa emergenza della notte.

La chiamata **Black-out all'ospedale** introduce tre pericoli contemporaneamente:

1. **Generatore in avaria**
2. **Reparto da evacuare**
3. **Pazienti critici**

La chiamata dispone di **10 round** e consente di assegnare fino a **4 unità**, rispetto alle 3 previste nelle fasi ordinarie.

Per vincere la partita è necessario risolvere tutte le chiamate della fase finale e mantenere l'Indice di Crisi al di sotto di 100.

---

## 6. Organizzazione dei contenuti

I dati relativi a tratti, oggetti, pericoli e chiamate sono conservati in file XML all'interno di:

```text
src/main/resources/content/
```

Questa organizzazione separa i dati di gioco dalla logica applicativa, permettendo di intervenire sui contenuti senza modificare le classi Java responsabili del loro utilizzo.

I mezzi e le relative manovre rimangono invece implementati nel codice, nel package `model.fleet`, perché rappresentano componenti dotati di comportamenti specifici.

Per approfondire il caricamento, la validazione e la gestione dei contenuti si rimanda alla pagina [[Persistenza XML](https://github.com/matteopinna-unicam/rpg125885/wiki/Persistenza-XML)](Persistenza-XML).