# Architettura

Il codice è organizzato secondo un’architettura **a livelli**, nella
quale ogni componente dipende esclusivamente dai livelli sottostanti.
Questa separazione mantiene il dominio indipendente dai dettagli
implementativi: il modello non conosce il motore di gioco, il motore non
dipende dalla persistenza e soltanto il livello dell’interfaccia grafica
utilizza JavaFX.

Il package radice del progetto è `it.unicam.cs.mpgc.rpg125885`.

## Panoramica dei livelli

``` mermaid
flowchart TD
    app["app - composition root"] --> ui["ui.javafx - schermate JavaFX"]
    app --> service["service - GameService"]
    ui --> service
    service --> engine["engine - regole e logica di gioco"]
    service --> persistence["persistence - XML, SAX, DOM, XPath, XSD"]
    engine --> content["content - cataloghi e registri"]
    persistence --> content
    content --> model["model - entità del dominio"]
    engine --> model
    persistence --> model
    ui -.-> engine
    ui -.-> model
    ui -.-> persistence
```

Le dipendenze tra i package sono state verificate analizzando gli
`import` del codice. In particolare, `model` non importa classi
appartenenti ad altri package del progetto: costituisce quindi il
livello più indipendente dell’architettura.

Le frecce tratteggiate indicano che le view non creano né configurano il
motore o la persistenza: lavorano sui tipi che `GameService`
restituisce o richiede, come `Intervention`, `BaseOption`, `Unit`,
`SaveSlotInfo` e `PersistenceException`. L'unica eccezione è il turno di
un'unità: `GameService` restituisce l'`Intervention` già pronto e
`InterventionView` gli passa l'azione scelta dal giocatore, creando il
comando corrispondente (`InterveneAction`, `ManeuverAction`,
`SupplyAction` o `TakeCoverAction`, con il bersaglio in `TargetChoice`).
La view decide quale azione eseguire, mentre il motore la valida e ne
calcola gli effetti (pattern Command). Il package `app`, in quanto
composition root, importa invece tutti gli altri package per costruire
le implementazioni concrete.

## I package

### `model` — Il dominio

Contiene le entità e i valori che rappresentano il dominio del gioco. Le
classi di questo livello descrivono lo stato e le caratteristiche degli
oggetti, senza occuparsi della persistenza o dell’interfaccia grafica.

| Sotto-package    | Contenuto                                                                                                                        |
|------------------|----------------------------------------------------------------------------------------------------------------------------------|
| `model.fleet`    | `Combatant` (astratta), `Unit`, `Fleet`, `Stats`, `Gauge`, `Trait`, `Agency`, l’interfaccia `VehicleType` e i sei mezzi concreti |
| `model.hazard`   | `Hazard`, `HazardTemplate` (dati letti dall’XML), `InterventionType`                                                             |
| `model.maneuver` | `Usable`, `Maneuver`, `AbstractManeuver`, manovre di intervento, recupero e riparo, `TargetScope` e `Targets`                    |
| `model.item`     | `Item`, `Gear` (dotazioni), `Supply` con `ToolSupply` e `RecoverySupply`, `Inventory`                                            |
| `model.combat`   | Contratto `EffectCalculator`, classe di utilità `EffectApplier`, eventi `InterventionEvent` (interfaccia sealed) e `InterventionListener` |
| `model.shift`    | `Shift`, `Phase`, `Scenario`, `Requirements`, `Decision`, `Reward`, `CrisisIndex`, `GameState`, `ShiftReport`                    |

Un elemento centrale del modello è `Combatant`, la classe astratta
estesa sia da `Unit` sia da `Hazard`. Entrambi condividono così una
struttura comune, composta da nome, contatore di condizione e
iniziativa. Questo permette al sistema di gestione dei turni di
trattarli attraverso un’unica astrazione.

### `content` — Cataloghi e registri

Questo package gestisce l’accesso ai contenuti del gioco e la
registrazione delle implementazioni disponibili.

- **`ContentCatalog`**: interfaccia in sola lettura per consultare,
  tramite identificativo, pericoli, oggetti, tratti e dati del turno.
- **`VehicleTypeRegistry`**: punto centralizzato in cui vengono
  registrati i tipi di mezzo disponibili.
- **`ManeuverCatalog`**: associa gli identificativi alle manovre dei
  mezzi registrati e segnala eventuali duplicati.

Il package separa la disponibilità dei contenuti dalla logica che li
utilizza, consentendo al motore di accedere ai cataloghi senza conoscere
direttamente la struttura dei file XML.

### `engine` — Le regole del gioco

Contiene la logica applicativa e le regole che determinano il
funzionamento della partita.

| Sotto-package         | Responsabilità                                                                                                                                      |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| `engine.rules`        | `StandardEffectCalculator`, responsabile delle formule di calcolo, `RandomSource` e `JavaRandomSource`                                              |
| `engine.intervention` | `Intervention`, che gestisce il combattimento a turni, le azioni (`InterventionAction` e implementazioni), `TurnOrderPolicy` e `ReadinessTurnOrder` |
| `engine.behavior`     | `HazardBehavior`, con `SteadyBehavior`, `EscalatingBehavior`, `SpreadingBehavior` e `BehaviorRegistry`                                              |
| `engine.progression`  | `ProgressionService`, `LevelCurve` e `LinearLevelCurve`, per la gestione della progressione delle unità                                             |
| `engine.dispatch`     | `FleetBuilder`, `RequirementPolicy` e `ProportionalMalusPolicy`, `ScenarioFactory`, `ShiftDirector`                                                 |

Il coordinamento della notte è affidato a `ShiftDirector`, che gestisce
l’avanzamento della partita fase per fase. Opera sul `GameState`
ricevuto e non conosce né l’interfaccia grafica né i meccanismi di
salvataggio.

La separazione in sotto-package consente di mantenere distinte le
formule di calcolo, la gestione degli interventi, il comportamento dei
pericoli, la progressione delle unità e il coordinamento delle fasi di
gioco.

### `persistence` — Persistenza e validazione

Questo livello gestisce il salvataggio e il caricamento delle partite,
mantenendo separati i dettagli del formato XML dal resto
dell’applicazione.

- **`GameRepository`**: contratto che definisce le operazioni di
  salvataggio e caricamento, indipendentemente dal formato utilizzato.
- **`persistence.xml`**: contiene le implementazioni dedicate alla
  gestione dei dati XML:
  - `XmlContentCatalog`, che utilizza SAX per la lettura dei cataloghi;
  - `XmlGameRepository`, che implementa il repository delle partite;
  - `GameStateXmlWriter` e `GameStateXmlReader`, basati su DOM, per la
    scrittura e la lettura dello stato di gioco;
  - `XmlSchemaValidator`, che utilizza XSD per la validazione dei
    documenti.

Per ulteriori dettagli si rimanda alla pagina [Persistenza XML](Persistenza-XML).

### `service` — La facciata applicativa

`GameService` costituisce il punto d’ingresso principale per le
interfacce dell’applicazione. Espone le operazioni necessarie per
gestire una partita, come comporre la flotta, assegnare le unità,
avviare e concludere gli interventi, salvare e caricare i progressi.

La classe funge da **facciata**: coordina l’accesso al motore di gioco,
ai cataloghi e alla persistenza, nascondendone i dettagli implementativi
ai livelli superiori.

In questo modo, l’interfaccia grafica non deve interagire direttamente
con i componenti interni del motore o con le classi responsabili della
gestione dei file. La stessa facciata potrebbe inoltre essere utilizzata
da un’interfaccia testuale o web, senza dover modificare la logica
sottostante.

### `ui.javafx` — Interfaccia grafica

Contiene le schermate e i componenti dell’interfaccia realizzati con
JavaFX.

| Classe                          | Responsabilità                                                                                                           |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| `RpgApplication`                | Classe `Application` di JavaFX; costruisce il servizio in `init()`, al di fuori del JavaFX Application Thread            |
| `SceneNavigator`                | Gestisce la navigazione tra le schermate ed è l’unica classe che conosce tutte le view                                   |
| `MainMenuView`                  | Menu principale: nuova partita, caricamento e uscita                                                                     |
| `FleetBuilderView`              | Composizione della flotta attraverso il sistema a punti                                                                  |
| `DispatchView`                  | Sala operativa: gestione delle chiamate, assegnazioni e anteprima del malus                                              |
| `InterventionView`              | Schermata degli interventi a turni; implementa `InterventionListener`                                                    |
| `BaseView`                      | Schermata della sosta in base                                                                                            |
| `FleetView`                     | Consultazione delle schede delle unità, gestione delle dotazioni e salvataggio                                           |
| `LoadGameView`                  | Elenco dei salvataggi disponibili                                                                                        |
| `ShiftReportView`               | Visualizzazione del rapporto finale della notte                                                                          |
| `StatsTable`, `BackgroundTasks` | Componenti di supporto per le statistiche e per l’esecuzione in background delle operazioni di caricamento e salvataggio |

Le view utilizzano `GameService` per richiedere le operazioni di gioco e
accedono alle classi del modello necessarie per rappresentare i dati
ricevuti. Non gestiscono direttamente la persistenza né implementano le
regole del motore.

### `app` — Avvio e composizione dell’applicazione

Il package `app` contiene i componenti necessari all’avvio e alla
configurazione dell’applicazione.

- **`AppContext`**: rappresenta la *composition root*, ovvero il punto
  in cui vengono selezionate le implementazioni concrete delle
  dipendenze e vengono collegati i diversi componenti dell’applicazione.
- **`Main`**: avvia l’applicazione e passa a `RpgApplication` una
  factory per la creazione di `GameService` tramite `AppContext`.

Questa organizzazione evita che la UI dipenda direttamente dalla
composition root: l’interfaccia riceve una factory e non deve conoscere
i dettagli della configurazione interna.

## Flusso di una partita

Il diagramma seguente mostra la collaborazione tra interfaccia grafica,
servizio applicativo e motore durante una partita, dalla creazione di un
nuovo turno fino alla conclusione di un intervento.

``` mermaid
sequenceDiagram
    participant UI as View JavaFX
    participant S as GameService
    participant D as ShiftDirector
    participant F as ScenarioFactory
    participant I as Intervention

    UI->>S: startNewGame(builder)
    S->>D: new ShiftDirector(GameState)

    UI->>S: preview / assign(chiamata, unita)
    S->>D: RequirementPolicy.assess

    UI->>S: beginIntervention(scelta)
    S->>D: begin
    D->>F: create(chiamata, scelta, unita, efficacia)
    F-->>UI: Intervention

    UI->>I: addListener(view), start()

    loop Un turno per unita
        UI->>I: submit(azione)
        I-->>UI: eventi (onEvent)
    end

    UI->>S: finishIntervention()
    S->>D: Aggiornamento stato, esperienza, premio e registro

    UI->>S: closePhase() / applyBase(opzione)
```

Il flusso si articola in quattro passaggi:

1.  **Preparazione dell’intervento.** La view richiede al servizio di
    preparare l’intervento. Il `ShiftDirector` coordina l’operazione,
    mentre la `RequirementPolicy` valuta l’efficacia delle unità
    assegnate. La `ScenarioFactory` utilizza i dati ricevuti per
    costruire l’intervento.

2.  **Avvio e gestione dei turni.** La view si registra come listener
    dell’`Intervention` e avvia il combattimento. Il motore gestisce
    autonomamente i turni dei pericoli e si ferma quando deve agire
    un’unità controllata dal giocatore.

3.  **Esecuzione delle azioni.** La view invia al motore l’azione scelta
    dal giocatore tramite `submit()`. L’intervento produce eventi
    attraverso `InterventionListener`, che la view utilizza per
    aggiornare il registro e rappresentare gli effetti delle azioni.

4.  **Conclusione e avanzamento.** Quando l’intervento termina, la view
    richiede a `GameService` di finalizzarlo. Il `ShiftDirector` applica
    le conseguenze previste, tra cui aggiornamento dell’Indice di Crisi,
    assegnazione dell’esperienza, gestione delle ricompense e
    registrazione dell’esito. Al termine della fase, il servizio
    gestisce la chiusura e l’eventuale sosta in base prima di passare
    alla fase successiva.

## Principi architetturali

L’organizzazione del progetto si basa su alcuni principi:

- **Separazione delle responsabilità:** ogni package ha un compito
  specifico e delimitato.
- **Indipendenza del dominio:** il modello non dipende dai livelli
  applicativi o infrastrutturali.
- **Dipendenza da contratti:** componenti come `GameRepository`,
  `VehicleType` e `EffectCalculator` permettono di separare le
  interfacce dalle implementazioni concrete.
- **Centralizzazione della configurazione:** `AppContext` raccoglie la
  composizione delle dipendenze.
- **Separazione tra interfaccia e logica:** JavaFX si occupa della
  presentazione e dell’interazione con il giocatore, mentre le regole
  rimangono nel motore.

Queste scelte rendono il progetto più semplice da testare, estendere e
mantenere, limitando l’impatto delle modifiche a un singolo componente
sui livelli che non ne dipendono direttamente.
