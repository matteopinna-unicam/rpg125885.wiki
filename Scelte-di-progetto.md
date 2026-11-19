# Scelte di progetto

Questa pagina descrive le principali decisioni progettuali alla base di *Il Turno Rosso*, illustrando i principi adottati, i pattern utilizzati e le soluzioni tecniche implementate.

L'obiettivo è mantenere il codice organizzato, favorire la separazione delle responsabilità e rendere il sistema facilmente estendibile, testabile e manutenibile.

## Principi SOLID

La progettazione tiene conto dei cinque principi SOLID, applicandoli alle diverse componenti dell'applicazione.

### Single Responsibility Principle (SRP)

Ogni classe è progettata per avere una responsabilità specifica e ben delimitata. La separazione dei compiti evita che una singola componente debba occuparsi contemporaneamente di aspetti differenti della logica applicativa.

Alcuni esempi:

- `Intervention` gestisce esclusivamente i turni di un intervento. Le formule di calcolo sono delegate a `StandardEffectCalculator`, mentre la selezione dei bersagli da parte dei pericoli è gestita dalle implementazioni di `HazardBehavior`.
- `ShiftDirector` coordina l'avanzamento della notte, ma delega il calcolo dei malus a `RequirementPolicy` e la costruzione degli interventi a `ScenarioFactory`.
- La persistenza è suddivisa in componenti distinti: `GameStateXmlWriter` scrive i dati, `GameStateXmlReader` li legge, `XmlSchemaValidator` ne verifica la struttura e `XmlGameRepository` gestisce i file di salvataggio.
- Nell'interfaccia grafica, `SceneNavigator` centralizza la navigazione e conosce tutte le schermate. Il calcolo del rapporto dell'alba (`ShiftReport`) e la definizione dei nomi dei mezzi sono mantenuti al di fuori delle view.

Questa suddivisione rende più semplice intervenire su una funzionalità senza coinvolgere componenti che svolgono compiti differenti.

### Open/Closed Principle (OCP)

Il sistema è progettato per consentire l'introduzione di nuove funzionalità attraverso nuove implementazioni, limitando la necessità di modificare le classi già esistenti.

Alcuni esempi:

- Un nuovo mezzo viene introdotto attraverso una nuova implementazione di `VehicleType`.
- Un nuovo comportamento dei pericoli viene aggiunto creando una nuova implementazione di `HazardBehavior`.
- Una nuova regola per la valutazione dei requisiti viene introdotta implementando `RequirementPolicy`.
- Una nuova curva di progressione può essere aggiunta attraverso una nuova implementazione di `LevelCurve`.

Le nuove implementazioni vengono poi registrate in `AppContext`, che centralizza la configurazione delle dipendenze.

Per un esempio pratico del processo di estensione si rimanda alla pagina [Estendere il gioco](Estendere-il-gioco).

### Liskov Substitution Principle (LSP)

Le implementazioni rispettano i contratti definiti dalle rispettive classi base e interfacce, permettendo di utilizzare componenti differenti attraverso le stesse astrazioni.

Nel progetto questo principio si concretizza in diversi punti:

- `Unit` e `Hazard` estendono entrambi `Combatant` e possono quindi essere gestiti attraverso la stessa astrazione nella coda dei turni.
- Manovre e consumabili implementano entrambi `Usable`. L'intervento può quindi utilizzarli attraverso `UsableAction`, senza dover conoscere ogni singola implementazione.
- Le sottoclassi rispettano i vincoli delle classi base. Ad esempio, nessuna manovra può portare un `Gauge` sotto zero, perché il controllo è garantito direttamente da `Gauge`.

### Interface Segregation Principle (ISP)

Le interfacce sono mantenute piccole e specifiche, in modo che le classi implementatrici dipendano soltanto dalle operazioni di cui hanno effettivamente bisogno.

Esempi:

- `RandomSource` espone soltanto due metodi.
- `LevelCurve` definisce un unico contratto per il calcolo della progressione.
- `HazardBehavior` e `InterventionListener` sono interfacce funzionali.
- `ContentCatalog` espone esclusivamente operazioni di lettura.

Questa scelta riduce l'accoppiamento e semplifica la creazione di implementazioni alternative, soprattutto nei test.

### Dependency Inversion Principle (DIP)

Le componenti di alto livello dipendono da contratti e astrazioni, anziché vincolarsi direttamente alle implementazioni concrete.

Le dipendenze vengono ricevute attraverso i costruttori:

- `GameService` riceve `ContentCatalog`, `GameRepository` e `RequirementPolicy`.
- `Intervention` riceve `EffectCalculator`, `RandomSource` e `TurnOrderPolicy`.

La scelta delle implementazioni concrete è centralizzata in `AppContext`, che svolge il ruolo di *composition root*.

Questa organizzazione permette di sostituire facilmente le dipendenze durante i test. Ad esempio, la casualità può essere controllata attraverso `ScriptedRandom`, mentre la persistenza può essere sostituita utilizzando una cartella temporanea.

## Design pattern

Nel progetto sono stati utilizzati diversi design pattern per risolvere problemi ricorrenti e mantenere separate le responsabilità.

| Pattern | Dove viene utilizzato | Motivazione |
| --- | --- | --- |
| **Strategy** | `RequirementPolicy`, `TurnOrderPolicy`, `LevelCurve`, `EffectCalculator`, `HazardBehavior`, `RandomSource` | Permette di sostituire algoritmi e comportamenti senza modificare le classi che li utilizzano. |
| **Command** | `InterventionAction` e implementazioni (`ManeuverAction`, `SupplyAction`, `TakeCoverAction`, `StressAction`…) | Rappresenta le azioni di unità e pericoli come oggetti eseguibili attraverso un contratto comune. |
| **Template Method** | `UsableAction.execute()`, con i passaggi astratti `usable()` e `pay()` | Definisce un flusso comune per le azioni, lasciando alle implementazioni la definizione delle operazioni specifiche. |
| **Observer** | `InterventionListener`, implementato da `InterventionView` | Consente al motore di notificare gli eventi dell'intervento senza conoscere direttamente la schermata che li visualizza. |
| **Builder** | `FleetBuilder` | Gestisce la composizione progressiva della flotta, verificando il budget e il numero minimo di unità. |
| **Factory** | `ScenarioFactory`; `DoubleFunction<EffectCalculator>` fornita da `AppContext` | Centralizza la creazione degli interventi e dei calcolatori, che dipendono anche dall'efficacia della singola chiamata. |
| **Registry** | `VehicleTypeRegistry`, `BehaviorRegistry`, `ManeuverCatalog` | Associa gli identificativi ai componenti disponibili e centralizza la registrazione, rifiutando gli identificativi duplicati. |
| **Facade** | `GameService` | Fornisce alla UI un unico punto d'accesso alle operazioni applicative. Durante un intervento la UI gioca i turni direttamente sull'`Intervention` restituito da `GameService`. |
| **Repository** | `GameRepository` e `XmlGameRepository` | Separa le operazioni di persistenza dal formato concreto utilizzato per i salvataggi. |
| **Composition Root** | `AppContext` | Centralizza la creazione degli oggetti e il collegamento delle dipendenze. |

L'utilizzo di questi pattern non è fine a sé stesso: ciascuno risponde a un'esigenza concreta del progetto, contribuendo a ridurre le dipendenze dirette e a rendere le componenti più facilmente sostituibili.

## Altre scelte progettuali

### Contenuti definiti tramite dati

Pericoli, oggetti, tratti e configurazione della notte sono descritti attraverso file XML, validati mediante `content.xsd`.

Questa soluzione permette di modificare il bilanciamento, aggiornare le caratteristiche dei contenuti o aggiungere nuove chiamate senza dover ricompilare il codice Java.

I mezzi, invece, rimangono implementati in Java, poiché ciascuna tipologia presenta manovre e comportamenti specifici.

La distinzione tra dati e logica consente quindi di mantenere configurabili i contenuti senza rinunciare alla possibilità di definire comportamenti complessi nel codice.

### Immutabilità dove possibile

I dati che non devono cambiare durante l'esecuzione vengono rappresentati, ove possibile, attraverso strutture immutabili.

Tra questi:

- `Stats`
- `Trait`
- `HazardTemplate`
- `Scenario`
- `Requirements`
- gli eventi dell'intervento

Questi oggetti sono implementati come `record` e utilizzano copie difensive delle collezioni, attraverso metodi come `List.copyOf()` e `Map.copyOf()`.

Sono invece mutabili le entità il cui stato evolve durante una partita, come `Unit`, `Hazard`, `Gauge`, `Inventory` e `GameState`.

Questa distinzione riduce il rischio di modifiche accidentali ai dati e rende più prevedibile la gestione dello stato di gioco.

### Eventi sealed

`InterventionEvent` è definita come interfaccia `sealed`, con un `record` dedicato a ciascuna tipologia di evento.

La scelta limita l'insieme delle implementazioni ammesse e permette alla UI di gestire gli eventi attraverso il pattern matching.

In questo modo, il compilatore può verificare la copertura dei casi previsti, riducendo il rischio di lasciare eventi senza gestione.

### Stato derivato non salvato

Le statistiche effettive delle unità non vengono memorizzate direttamente nel salvataggio: sono ricalcolate a partire dal tipo di mezzo, dal livello, dal tratto e dalle dotazioni attraverso `Unit.effectiveStats()`.

Questa scelta evita di duplicare informazioni già ricavabili e riduce il rischio che il salvataggio contenga valori incoerenti rispetto alla configurazione effettiva dell'unità.

### Validazione nei costruttori

I vincoli fondamentali degli oggetti vengono verificati durante la loro creazione.

Valori non validi, come un budget negativo, una gravità minore o uguale a zero, un Indice di Crisi fuori dall'intervallo 0–100 o un identificativo vuoto, generano immediatamente un'eccezione con un messaggio in italiano.

La validazione anticipata impedisce che oggetti in uno stato non valido vengano utilizzati nelle successive fasi dell'applicazione.

### Salvataggio tra le fasi

Il salvataggio è consentito soltanto quando la partita si trova tra una fase e l'altra, senza assegnazioni o interventi in corso.

Questa condizione è verificata attraverso `ShiftDirector.isBetweenPhases()`.

La scelta semplifica la gestione della persistenza: non è necessario serializzare lo stato interno di un intervento interrotto o ricostruire successivamente una sequenza di turni incompleta.

### Interfaccia grafica reattiva

Le operazioni potenzialmente più onerose vengono eseguite al di fuori del JavaFX Application Thread, per evitare che l'interfaccia si blocchi durante il caricamento dei contenuti o l'accesso ai salvataggi.

Il caricamento iniziale dei contenuti avviene in `RpgApplication.init()`, mentre le operazioni di caricamento e salvataggio delle partite sono gestite attraverso `BackgroundTasks`.

In questo modo, le operazioni di I/O non interferiscono con la normale interazione del giocatore con l'interfaccia.

### Niente numeri magici

I valori costanti che regolano il comportamento del gioco sono definiti attraverso identificativi descrittivi, invece di essere disseminati direttamente nelle istruzioni.

Tra gli esempi:

- `MALUS_PER_MISSING`
- `EXEMPLARY_CHANCE`
- `SUCCESS_RELIEF`
- `DEFAULT_BUDGET`

Questa soluzione rende più semplice individuare, comprendere e modificare i parametri di gioco, migliorando la leggibilità e la manutenzione del codice.

## Considerazioni finali

Le decisioni descritte hanno un obiettivo comune: mantenere separati il dominio, le regole, la gestione dei dati e la presentazione.

L'uso combinato di interfacce, pattern progettuali, validazione e immutabilità permette di contenere l'accoppiamento tra le componenti e di rendere più semplice l'evoluzione del progetto.

La struttura non è pensata soltanto per far funzionare il gioco, ma anche per consentire di comprenderne il funzionamento, verificarne il comportamento e introdurre nuove funzionalità senza dover riscrivere le parti già esistenti.
