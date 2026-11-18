# Estendere il gioco

Il progetto è progettato per consentire l’introduzione di nuovi
contenuti e funzionalità limitando le modifiche al codice esistente.

A seconda del tipo di estensione, è possibile intervenire esclusivamente
sui file XML, aggiungere nuove implementazioni Java oppure sostituire le
strategie utilizzate dal motore attraverso la configurazione
centralizzata in `AppContext`.

Questa pagina illustra le principali possibilità di estensione e i
passaggi necessari per implementarle.

## Panoramica delle estensioni

| Voglio aggiungere…                                | Cosa si tocca                                 | Codice esistente da modificare    |
|---------------------------------------------------|-----------------------------------------------|-----------------------------------|
| Un pericolo, una chiamata, un oggetto o un tratto | File XML in `resources/content/`              | Nessuno                           |
| Un nuovo tipo di mezzo                            | Una classe che implementa `VehicleType`       | Una registrazione in `AppContext` |
| Un nuovo comportamento dei pericoli               | Una classe che implementa `HazardBehavior`    | Una registrazione in `AppContext` |
| Una nuova regola per i requisiti                  | Una classe che implementa `RequirementPolicy` | Una registrazione in `AppContext` |
| Una nuova curva dei livelli                       | Una classe che implementa `LevelCurve`        | Una registrazione in `AppContext` |
| Un diverso ordine dei turni                       | Una classe che implementa `TurnOrderPolicy`   | Una registrazione in `AppContext` |
| Formule di calcolo differenti                     | Una classe che implementa `EffectCalculator`  | Una registrazione in `AppContext` |
| Un formato di salvataggio alternativo             | Una classe che implementa `GameRepository`    | Una registrazione in `AppContext` |
| Una nuova interfaccia (testuale, web)             | Un nuovo package che utilizza `GameService`   | `Main`                            |

## Aggiungere nuovi contenuti tramite XML

Pericoli, chiamate, oggetti e tratti sono definiti attraverso file XML.
È quindi possibile introdurre nuovi elementi o modificare quelli
esistenti senza intervenire sul codice Java.

I file si trovano in `src/main/resources/content/` e sono validati
attraverso lo schema `content.xsd`.

### Aggiungere un pericolo

Per introdurre un nuovo pericolo è sufficiente aggiungere un elemento in
`hazards.xml`.

Ad esempio, per aggiungere uno sversamento chimico:

``` xml
<hazard id="chemical_spill" name="Sversamento chimico" gravity="70" pace="4"
        stress="10" escalation="8" behavior="escalating" xp="24">
    <modifier type="TECHNICAL" value="1.4"/>
    <modifier type="MEDICAL" value="0.6"/>
    <modifier type="COORDINATION" value="0.9"/>
</hazard>
```

Gli attributi principali descrivono le caratteristiche del pericolo:

- `id`: identificativo univoco utilizzato per riferirsi al pericolo.
- `name`: nome visualizzato nel gioco.
- `gravity`: gravità iniziale.
- `pace`: ritmo del pericolo.
- `stress`: stress generato.
- `escalation`: valore di aggravamento.
- `behavior`: identificativo del comportamento associato.
- `xp`: esperienza assegnata alla risoluzione.

I modificatori definiscono l’efficacia relativa dei diversi tipi di
intervento.

Alcune regole da rispettare:

- `behavior` deve corrispondere a un identificativo registrato nel
  `BehaviorRegistry`. I comportamenti disponibili inizialmente sono
  `steady`, `escalating` e `spreading`.
- Lo schema XSD non verifica che l’identificativo del comportamento sia
  effettivamente registrato: un identificativo sconosciuto genera un
  errore quando il pericolo deve agire.
- L’attributo `elevated="true"` identifica un pericolo in quota.
- Un modificatore non specificato assume valore `1.0`.

### Aggiungere una chiamata

Le chiamate vengono definite in `shift.xml`.

Per aggiungere un nuovo scenario occorre:

1.  Definire un elemento `<scenario>` con le caratteristiche della
    chiamata.
2.  Specificare i pericoli coinvolti attraverso `<hazard ref="..."/>`.
3.  Definire gli eventuali requisiti di personale e mezzi.
4.  Configurare le decisioni narrative e i relativi effetti.
5.  Definire gli esiti e le eventuali ricompense.
6.  Inserire la chiamata in una fase attraverso `<offer ref="..."/>`.

Esempio di scenario:

``` xml
<scenario id="tunnel_smoke" title="Fumo in galleria" district="Valle"
          rounds="6" busyPhases="1" ignorePenalty="10" failPenalty="14">
    <call>Esce fumo dalla galleria, ci sono auto ferme all'interno.</call>
    <hazard ref="chemical_spill"/>
    <requires agency="FIRE_BRIGADE" min="1"/>
    <requiresVehicle type="aerial_ladder"/>
    <decision question="La visibilità è quasi nulla. Come entrate?">
        <option text="Entrare subito" gravity="0" rounds="0" stress="8"/>
        <option text="Ventilare prima la galleria" gravity="-15" rounds="-1" stress="0"/>
    </decision>
    <outcome success="Galleria liberata e messa in sicurezza."
             failure="La galleria resta chiusa fino al mattino."/>
    <reward item="tool_kit"/>
</scenario>
```

I requisiti possono specificare il numero minimo di unità appartenenti a
un determinato ente oppure richiedere la presenza di uno specifico tipo
di mezzo.

Le decisioni narrative permettono di modificare le condizioni
dell’intervento attraverso gli effetti associati alle opzioni, come
variazioni della gravità, dei round disponibili e dello stress.

Le ricompense possono essere di due tipologie:

- **Oggetti:** attraverso gli attributi `item` e `quantity`.
- **Unità di rinforzo:** attraverso gli attributi `unit`, `callsign`,
  `crewLeader` e `trait`.

Una volta definito lo scenario, deve essere inserito nella fase
desiderata tramite un riferimento:

``` xml
<offer ref="tunnel_smoke"/>
```

### Validazione dei contenuti

All’avvio dell’applicazione, i file XML vengono validati attraverso
`content.xsd`.

Vengono inoltre verificati gli identificativi utilizzati per collegare i
diversi contenuti, come quelli relativi a pericoli, oggetti, tratti e
tipi di mezzo.

Un errore di validazione o un riferimento non valido impedisce il
corretto caricamento dei contenuti e genera un messaggio che identifica
il file interessato.

È importante distinguere questa validazione dai controlli eseguiti
durante la partita: ad esempio, un identificativo di comportamento non
registrato non viene intercettato dallo schema XSD, ma genera un errore
quando il comportamento viene richiesto dal motore.

### Aggiungere un oggetto o un tratto

Anche gli oggetti e i tratti possono essere introdotti senza modificare
il codice Java.

**Oggetti**

In `items.xml` è possibile definire diverse tipologie:

- `<gear>`: dotazioni equipaggiabili, caratterizzate da uno slot e da
  eventuali bonus alle statistiche.
- `<toolSupply>`: consumabili che riducono la gravità dei pericoli.
- `<recoverySupply>`: consumabili che permettono il recupero delle
  risorse delle unità.

**Tratti**

In `traits.xml` si definiscono i tratti delle unità, specificando gli
eventuali bonus alle statistiche e i moltiplicatori applicati alla
progressione o al recupero:

- bonus alle statistiche;
- `recoveryMultiplier`;
- `experienceMultiplier`.

## Aggiungere un nuovo tipo di mezzo

I mezzi sono implementati in Java attraverso l’interfaccia
`VehicleType`. Ogni tipologia definisce le proprie caratteristiche e le
manovre disponibili.

Per introdurre un nuovo mezzo occorre:

1.  Creare una classe nel package `model.fleet` che implementi
    `VehicleType`.
2.  Definire l’identificativo, il nome, l’ente di appartenenza, il costo
    e le statistiche di base.
3.  Specificare la crescita delle statistiche con il livello, il tipo di
    intervento principale e le manovre disponibili per ciascun livello.
4.  Indicare se il mezzo è acquistabile durante la composizione della
    flotta.
5.  Registrare la nuova implementazione in `AppContext.vehicleTypes()`.

Ad esempio:

``` java
registry.register(new RescueBoat());
```

Una volta registrato, il nuovo mezzo:

- compare automaticamente nella schermata di composizione della flotta;
- può essere richiesto nelle chiamate attraverso
  `<requiresVehicle type="..."/>`;
- viene gestito dal sistema di salvataggio e caricamento senza ulteriori
  modifiche.

Gli identificativi delle manovre devono essere univoci.
`ManeuverCatalog` controlla i duplicati e rifiuta le registrazioni non
valide.

**Aggiungere un nuovo ente**

L’introduzione di un ente non previsto richiede invece due modifiche:

- aggiungere un valore all’enum `Agency`;
- aggiornare l’enumerazione `Agency` definita in `content.xsd`.

## Aggiungere un nuovo comportamento dei pericoli

Il comportamento dei pericoli è gestito attraverso l’interfaccia
`HazardBehavior`.

Per introdurre una nuova strategia è sufficiente creare una classe che
implementi l’interfaccia e definisca il metodo `chooseAction()`.

Ad esempio, il seguente comportamento individua l’unità con la maggiore
Resistenza attuale e la seleziona come bersaglio di un’azione di stress:

``` java
public final class CornerBehavior implements HazardBehavior {
    @Override
    public InterventionAction chooseAction(Hazard hazard, Intervention intervention) {
        Unit strongest = intervention.activeUnits().stream()
                .max(Comparator.comparingInt(unit -> unit.endurance().current()))
                .orElseThrow();
        return new StressAction(hazard, strongest);
    }
}
```

Dopo aver creato la classe, occorre registrarla in
`AppContext.behaviors()`:

``` java
registry.register("cornering", new CornerBehavior());
```

Il nuovo comportamento può quindi essere associato ai pericoli nel file
`hazards.xml`:

``` xml
<hazard id="example" name="Pericolo di esempio" gravity="70" pace="4"
        stress="10" escalation="8" behavior="cornering" xp="24"/>
```

Se il nuovo comportamento richiede un’azione non ancora disponibile, è
possibile introdurla attraverso una nuova implementazione di
`InterventionAction`.

## Sostituire le regole di gioco

Le principali regole del motore sono definite attraverso interfacce e
strategie ricevute nei costruttori.

Questo permette di introdurre algoritmi alternativi senza modificare le
classi che li utilizzano.

Le principali estensioni disponibili sono:

- `RequirementPolicy`: calcolo dell’efficacia e dei malus in base ai
  requisiti.
- `LevelCurve`: calcolo della progressione dei livelli.
- `TurnOrderPolicy`: determinazione dell’ordine dei turni.
- `EffectCalculator`: calcolo degli effetti delle azioni e degli
  interventi.

Per utilizzare una nuova implementazione è necessario selezionarla nella
configurazione di `AppContext.create()`.

Ad esempio, per sostituire la politica dei requisiti e la curva di
progressione:

``` java
new GameService(content, vehicleTypes, repository,
        new StrictRequirementPolicy(),
        scenarioFactory,
        new ProgressionService(new QuadraticLevelCurve()));
```

In questo esempio `StrictRequirementPolicy` sostituisce
`ProportionalMalusPolicy`, mentre `QuadraticLevelCurve` sostituisce la
curva di progressione lineare.

La logica del servizio e il resto del motore continuano a utilizzare gli
stessi contratti, senza dover conoscere le nuove implementazioni.

## Introdurre un nuovo formato di salvataggio

La persistenza è disaccoppiata dal formato dei dati attraverso
l’interfaccia `GameRepository`.

Per introdurre un formato alternativo, ad esempio JSON, è sufficiente:

1.  Creare una nuova classe che implementi `GameRepository`.
2.  Implementare i metodi previsti dal contratto:
    - `save`;
    - `load`;
    - `listSlots`;
    - `delete`.
3.  Registrare la nuova implementazione in `AppContext`.
4.  Passarla a `GameService` durante la sua costruzione.

In questo modo, il motore di gioco e l’interfaccia grafica continuano a
utilizzare lo stesso contratto, senza dipendere dal formato effettivo
dei salvataggi.

## Aggiungere una nuova interfaccia

`GameService` espone le operazioni necessarie per gestire una partita
indipendentemente dalla tecnologia utilizzata per presentarle
all’utente.

È quindi possibile realizzare una nuova interfaccia, ad esempio testuale
o web, senza modificare il motore di gioco.

Una nuova UI può utilizzare gli stessi metodi già impiegati
dall’interfaccia JavaFX, tra cui:

- `newFleetBuilder()`;
- `assign()`;
- `beginIntervention()`;
- `Intervention.submit()`;
- `finishIntervention()`;
- `closePhase()`.

Per ricevere gli aggiornamenti prodotti durante un intervento, la nuova
interfaccia può registrarsi come `InterventionListener`, esattamente
come fa `InterventionView`.

L’operazione richiede quindi la creazione di un nuovo package dedicato
all’interfaccia e l’aggiornamento del punto di avvio in `Main`.

## Riepilogo

Le possibilità di estensione seguono una distinzione precisa:

- **Contenuti e bilanciamento:** si interviene sui file XML, senza
  modificare il codice Java.
- **Nuove tipologie e comportamenti:** si introducono nuove classi che
  implementano i contratti esistenti e le si registrano in `AppContext`.
- **Nuove regole e algoritmi:** si sostituiscono le strategie attraverso
  le interfacce già previste.
- **Nuove modalità di utilizzo:** si realizza una nuova interfaccia che
  comunica con il sistema attraverso `GameService`.

Questa organizzazione permette di ampliare progressivamente il gioco
mantenendo stabile il nucleo applicativo e limitando le modifiche alle
componenti effettivamente interessate.
