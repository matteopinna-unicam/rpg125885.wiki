# Diagrammi UML

I diagrammi mostrano le gerarchie e le collaborazioni principali. Per semplicità riportano solo gli attributi e i metodi utili a capire la struttura; l'elenco completo delle classi è in [Classi e responsabilità](Classi-e-responsabilità).

## 1. Unità, pericoli e tipi di mezzo

`Unit` e `Hazard` condividono la base astratta `Combatant`, così l'ordine dei turni li tratta allo stesso modo. Ogni unità ha un `VehicleType`, implementato da una classe per ogni mezzo.

```mermaid
classDiagram
    class Combatant {
        <<abstract>>
        -String name
        -Gauge condition
        +initiative() int
        +isActive() boolean
    }
    class Unit {
        -String crewLeader
        -int level
        -int experience
        +effectiveStats() Stats
        +equip(Gear) Optional~Gear~
        +levelUp()
    }
    class Hazard {
        -HazardTemplate template
        +gravity() Gauge
        +wasFacedIn(int) boolean
    }
    class VehicleType {
        <<interface>>
        +id() String
        +agency() Agency
        +cost() int
        +baseStats() Stats
        +maneuversAt(int) List~Maneuver~
    }
    class Gauge
    class Trait {
        <<record>>
    }
    class HazardTemplate {
        <<record>>
    }

    Combatant <|-- Unit
    Combatant <|-- Hazard
    Combatant *-- Gauge
    Unit --> VehicleType
    Unit --> Trait
    Hazard --> HazardTemplate
    VehicleType <|.. FireEngine
    VehicleType <|.. AerialLadder
    VehicleType <|.. Ambulance
    VehicleType <|.. MedicalCar
    VehicleType <|.. PatrolCar
    VehicleType <|.. AirAmbulance
```

## 2. Manovre e oggetti

Manovre e consumabili implementano entrambi `Usable`: l'intervento li usa allo stesso modo.

```mermaid
classDiagram
    class Usable {
        <<interface>>
        +name() String
        +scope() TargetScope
        +use(Unit, Targets, EffectCalculator) List~InterventionEvent~
    }
    class Maneuver {
        <<interface>>
        +id() String
        +resourceCost() int
    }
    class AbstractManeuver {
        <<abstract>>
    }
    class Item {
        <<abstract>>
        -String id
        -String name
    }
    class Supply {
        <<abstract>>
    }

    Usable <|-- Maneuver
    Maneuver <|.. AbstractManeuver
    AbstractManeuver <|-- InterventionManeuver
    AbstractManeuver <|-- RecoveryManeuver
    AbstractManeuver <|-- CoverManeuver
    Item <|-- Gear
    Item <|-- Supply
    Usable <|.. Supply
    Supply <|-- ToolSupply
    Supply <|-- RecoverySupply
```

## 3. Azioni dell'intervento (Command e Template Method)

Ogni mossa è un `InterventionAction`. Le azioni del giocatore che usano un `Usable` condividono il flusso di `UsableAction.execute()`: risolvono i bersagli, pagano il costo con `pay()` e applicano l'effetto.

```mermaid
classDiagram
    class InterventionAction {
        <<interface>>
        +actor() Combatant
        +execute(Intervention) List~InterventionEvent~
    }
    class UsableAction {
        <<abstract>>
        +execute(Intervention) List~InterventionEvent~
        ~usable() Usable
        ~pay()
    }

    InterventionAction <|.. UsableAction
    UsableAction <|-- InterveneAction
    UsableAction <|-- ManeuverAction
    UsableAction <|-- SupplyAction
    InterventionAction <|.. TakeCoverAction
    InterventionAction <|.. StressAction
    InterventionAction <|.. SpreadStressAction
    InterventionAction <|.. EscalateAction
```

## 4. Intervento e strategie (Strategy e Observer)

`Intervention` riceve nel costruttore le strategie che usa e notifica gli eventi agli osservatori registrati.

```mermaid
classDiagram
    class Intervention {
        +addListener(InterventionListener)
        +start() List~InterventionEvent~
        +submit(InterventionAction) List~InterventionEvent~
        +status() InterventionStatus
    }
    class EffectCalculator {
        <<interface>>
    }
    class RandomSource {
        <<interface>>
    }
    class TurnOrderPolicy {
        <<interface>>
    }
    class HazardBehavior {
        <<interface>>
        +chooseAction(Hazard, Intervention) InterventionAction
    }
    class InterventionListener {
        <<interface>>
        +onEvent(InterventionEvent)
    }

    Intervention --> EffectCalculator
    Intervention --> RandomSource
    Intervention --> TurnOrderPolicy
    Intervention --> BehaviorRegistry
    BehaviorRegistry o-- HazardBehavior
    Intervention --> "*" InterventionListener
    EffectCalculator <|.. StandardEffectCalculator
    RandomSource <|.. JavaRandomSource
    TurnOrderPolicy <|.. ReadinessTurnOrder
    HazardBehavior <|.. SteadyBehavior
    HazardBehavior <|.. EscalatingBehavior
    HazardBehavior <|.. SpreadingBehavior
    InterventionListener <|.. InterventionView
```

## 5. Servizio, notte e persistenza

`GameService` è la facciata usata dalla UI. Dipende solo da interfacce: le implementazioni concrete sono scelte in `AppContext`.

```mermaid
classDiagram
    class GameService
    class ShiftDirector
    class ScenarioFactory
    class ProgressionService
    class RequirementPolicy {
        <<interface>>
    }
    class LevelCurve {
        <<interface>>
    }
    class ContentCatalog {
        <<interface>>
    }
    class GameRepository {
        <<interface>>
    }
    class GameState

    AppContext ..> GameService : crea
    GameService --> ContentCatalog
    GameService --> GameRepository
    GameService --> RequirementPolicy
    GameService --> ScenarioFactory
    GameService --> ProgressionService
    GameService --> ShiftDirector
    ShiftDirector --> GameState
    ProgressionService --> LevelCurve
    RequirementPolicy <|.. ProportionalMalusPolicy
    LevelCurve <|.. LinearLevelCurve
    ContentCatalog <|.. XmlContentCatalog
    GameRepository <|.. XmlGameRepository
    XmlGameRepository --> GameStateXmlWriter
    XmlGameRepository --> GameStateXmlReader
    XmlGameRepository --> XmlSchemaValidator
```
