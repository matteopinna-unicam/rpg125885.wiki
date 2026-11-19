# Classi e responsabilità

Questa pagina elenca tutte le classi, interfacce, record ed enum del codice applicativo (`src/main/java`), con la responsabilità di ciascuno. Il package radice `it.unicam.cs.mpgc.rpg125885` è omesso.

Per la visione d'insieme dei livelli si veda [Architettura](Architettura); per le relazioni tra le classi principali, [Diagrammi UML](Diagrammi-UML).

---

## `app`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| classe | `AppContext` | Composition root: sceglie le implementazioni concrete (contenuto XML, repository, casualità, strategie) e costruisce il `GameService`. Registra i tipi di mezzo e i comportamenti dei pericoli e verifica all'avvio che gli id delle manovre siano unici |
| classe | `Main` | Punto d'ingresso: avvia `RpgApplication` passandole la factory che crea il `GameService` tramite `AppContext` |

## `service`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| classe | `GameService` | Facciata unica per l'interfaccia: nuova partita, salvataggi, stato della notte, assegnazioni, interventi, base e dotazioni. Nasconde motore, contenuto e persistenza. Definisce i rifornimenti iniziali e il pacchetto di rifornimento |

## `content`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| interfaccia | `ContentCatalog` | Accesso in sola lettura a pericoli, oggetti, tratti e turno, cercati per id |
| classe | `VehicleTypeRegistry` | Registro dei tipi di mezzo per id; rifiuta gli id duplicati; restituisce i tipi acquistabili |
| classe | `ManeuverCatalog` | Associa gli id alle manovre di tutti i mezzi registrati e rifiuta gli id duplicati. `AppContext` la costruisce all'avvio, così due manovre con lo stesso id impediscono l'avvio con un errore chiaro |

## `model.fleet`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| classe astratta | `Combatant` | Base comune di unità e pericoli: nome, contatore di condizione, iniziativa, stato attivo |
| classe | `Unit` | Un'unità della flotta: tipo, capo-equipaggio, tratto, livello, esperienza, Resistenza e Risorse, dotazioni, riparo, occupazione. Calcola le statistiche effettive |
| classe | `Fleet` | Le unità della flotta e l'inventario condiviso; aggiunge rinforzi rifiutando i nominativi duplicati; restituisce le unità disponibili in una fase |
| record | `Stats` | Le sette statistiche, con somma (`plus`) e moltiplicazione (`times`) |
| classe | `Gauge` | Contatore limitato tra 0 e un massimo (Resistenza, Risorse, gravità); applica aumenti e diminuzioni restituendo la quantità effettiva |
| enum | `GaugeKind` | Quale contatore di un'unità: Resistenza o Risorse |
| record | `Trait` | Tratto del capo-equipaggio: bonus alle statistiche e moltiplicatori di recupero ed esperienza |
| enum | `Agency` | Gli enti: Vigili del Fuoco, 118, Polizia |
| interfaccia | `VehicleType` | Contratto di un tipo di mezzo: id, nome, ente, costo, statistiche base e crescita, tipo di intervento principale, manovre per livello, acquistabilità |
| classe | `FireEngine` | Autopompa serbatoio |
| classe | `AerialLadder` | Autoscala |
| classe | `Ambulance` | Ambulanza |
| classe | `MedicalCar` | Automedica |
| classe | `PatrolCar` | Pattuglia |
| classe | `AirAmbulance` | Elisoccorso: non acquistabile, senza crescita né manovre avanzate |

## `model.hazard`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| record | `HazardTemplate` | Dati di un pericolo letti dall'XML: gravità, ritmo, modificatori, quota, stress, aggravamento, comportamento, esperienza |
| classe | `Hazard` | Un pericolo in un intervento: gravità corrente e ultimo round in cui è stato affrontato |
| enum | `InterventionType` | Tecnico, sanitario, coordinamento; ognuno sa quale statistica usare |

## `model.maneuver`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| interfaccia | `Usable` | Tutto ciò che un'unità può usare in un intervento: nome, bersagli, effetto |
| interfaccia | `Maneuver` | Un `Usable` con id e costo in Risorse |
| classe astratta | `AbstractManeuver` | Dati comuni delle manovre (id, nome, costo, bersagli) |
| classe | `InterventionManeuver` | Manovra che riduce la gravità: tipo, potenza, potenza in quota, se ignora le resistenze |
| classe | `RecoveryManeuver` | Manovra che fa recuperare Resistenza o Risorse |
| classe | `CoverManeuver` | Manovra che mette al riparo le unità bersaglio |
| enum | `TargetScope` | Un pericolo, tutti i pericoli, un'unità, tutte le unità, sé stessi |
| record | `Targets` | I bersagli risolti di un'azione (unità e pericoli) |

## `model.item`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| classe astratta | `Item` | Oggetto con id, nome e descrizione; l'uguaglianza si basa sull'id |
| classe | `Gear` | Dotazione equipaggiabile in uno slot, con bonus alle statistiche |
| enum | `GearSlot` | Slot delle dotazioni: testa, corpo, attrezzo |
| classe astratta | `Supply` | Consumabile utilizzabile in un intervento (è un `Item` e un `Usable`) |
| classe | `ToolSupply` | Consumabile che riduce di una quantità fissa la gravità di un pericolo |
| classe | `RecoverySupply` | Consumabile che fa recuperare a un'unità una quantità fissa di Resistenza o Risorse |
| classe | `Inventory` | Quantità degli oggetti posseduti; impedisce quantità negative |

## `model.combat`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| interfaccia | `EffectCalculator` | Contratto delle formule: riduzione di gravità, stress subito, recupero |
| record | `EffectResult` | Risultato di una riduzione: quantità e se l'intervento è esemplare |
| classe | `EffectApplier` | Classe di utilità che applica riduzioni e recuperi ai contatori e produce gli eventi corrispondenti |
| interfaccia sealed | `InterventionEvent` | Gli eventi di un intervento, un `record` per tipo (round iniziato, gravità ridotta, stress inflitto, pericolo risolto…) |
| interfaccia | `InterventionListener` | Osservatore degli eventi di un intervento |

## `model.shift`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| classe | `Shift` | La notte: id ed elenco ordinato delle fasi |
| record | `Phase` | Una fase: orario, tipo, chiamate |
| enum | `PhaseType` | Chiamate, sosta in base, finale |
| record | `Scenario` | Una chiamata: testi, pericoli, round, requisiti, scelta narrativa, penalità, occupazione, premio |
| record | `Requirements` | Minimo di unità per ente e tipi di mezzo richiesti |
| record | `Decision` | Domanda narrativa con due opzioni |
| record | `DecisionOption` | Effetti di una risposta: variazione di gravità, round, stress iniziale |
| record | `Reward` | Premio di una chiamata (oggetto o rinforzo), applicato alla flotta |
| classe | `CrisisIndex` | Indice di Crisi tra 0 e 100; critico a 100 |
| classe | `GameState` | Stato salvabile della partita: flotta, turno, fase corrente, Indice di Crisi, registro, uso dell'elisoccorso |
| record | `CallRecord` | Voce del registro: chiamata, esito, unità coinvolte |
| enum | `CallOutcome` | Risolta, fallita, ignorata |
| enum | `ShiftOutcome` | In corso, vittoria, sconfitta |
| record | `ShiftReport` | Rapporto dell'alba: chiamate per esito, migliori unità, Indice di Crisi finale |

## `engine.rules`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| classe | `StandardEffectCalculator` | Implementazione delle formule con variazione casuale, intervento esemplare, riparo ed efficacia |
| interfaccia | `RandomSource` | Fonte di numeri casuali, sostituibile nei test |
| classe | `JavaRandomSource` | `RandomSource` basata su `java.util.Random`, con seme opzionale |

## `engine.intervention`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| classe | `Intervention` | Conduce un intervento a turni: round, coda dei turni, turni automatici dei pericoli, attesa dell'azione del giocatore, fine, notifica degli eventi |
| enum | `InterventionStatus` | In corso, risolto, fallito |
| interfaccia | `InterventionAction` | Un'azione eseguibile da un combattente (Command) |
| classe astratta | `UsableAction` | Flusso comune delle azioni che usano un `Usable`: risolve i bersagli, paga il costo, applica l'effetto (Template Method) |
| classe | `InterveneAction` | Azione "Intervieni": gratuita, potenza 1,0, tipo principale del mezzo |
| classe | `ManeuverAction` | Usa una manovra pagandone il costo in Risorse |
| classe | `SupplyAction` | Usa un consumabile togliendolo dall'inventario |
| classe | `TakeCoverAction` | Mette al riparo l'unità |
| classe | `StressAction` | Un pericolo infligge stress a un'unità |
| classe | `SpreadStressAction` | Un pericolo infligge il 60% del suo stress a più unità |
| classe | `EscalateAction` | Un pericolo si aggrava |
| record | `TargetChoice` | Il bersaglio scelto dal giocatore (pericolo, unità o nessuno) |
| interfaccia | `TurnOrderPolicy` | Strategia per l'ordine dei turni |
| classe | `ReadinessTurnOrder` | Ordine per iniziativa decrescente, unità prima a parità |

## `engine.behavior`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| interfaccia | `HazardBehavior` | Strategia con cui un pericolo sceglie la sua azione |
| classe | `SteadyBehavior` | Stress all'unità con meno Resistenza |
| classe | `EscalatingBehavior` | Si aggrava se nessuno l’ha affrontato dall’inizio del round precedente, altrimenti stress a un’unità casuale |
| classe | `SpreadingBehavior` | Stress ridotto a tutte le unità |
| classe | `BehaviorRegistry` | Registro dei comportamenti per id; rifiuta i duplicati |

## `engine.progression`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| classe | `ProgressionService` | Divide l'esperienza tra le unità attive e gestisce le salite di livello |
| interfaccia | `LevelCurve` | Strategia: esperienza totale richiesta per lasciare un livello |
| classe | `LinearLevelCurve` | Curva lineare: 50 × livello |
| record | `LevelUp` | Notifica di un'unità salita di livello |

## `engine.dispatch`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| classe | `ShiftDirector` | Conduce la notte fase per fase: assegnazioni, avvio e chiusura degli interventi, conseguenze, base, fine del turno |
| classe | `FleetBuilder` | Composizione della flotta con budget e minimo di unità (Builder) |
| classe | `ScenarioFactory` | Trasforma una chiamata in un `Intervention` applicando scelta narrativa ed efficacia |
| interfaccia | `RequirementPolicy` | Strategia che trasforma i requisiti mancanti in un'efficacia |
| classe | `ProportionalMalusPolicy` | −20% per requisito mancante, minimo 40% |
| record | `DispatchAssessment` | Requisiti mancanti ed efficacia risultante |
| record | `Assignment` | Le unità assegnate a una chiamata |
| record | `InterventionReport` | Conseguenze di un intervento concluso: esito, testo, livelli guadagnati, premio |
| enum | `BaseOption` | Riposo o rifornimento |

## `persistence`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| interfaccia | `GameRepository` | Contratto di salvataggio indipendente dal formato: salva, carica, elenca, elimina |
| classe | `PersistenceException` | Eccezione controllata con un messaggio da mostrare all'utente |
| record | `SaveSlotInfo` | Riepilogo di uno slot: nome della flotta, data, fase, Indice di Crisi, numero di unità |

## `persistence.xml`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| classe | `XmlContentCatalog` | `ContentCatalog` letto con SAX dai file XML e validato con `content.xsd`; controlla i riferimenti tra id |
| classe | `XmlGameRepository` | `GameRepository` su file XML, uno per slot; valida con `savegame.xsd`; elenca gli slot con XPath |
| classe | `GameStateXmlWriter` | Scrive un `GameState` in un documento DOM |
| classe | `GameStateXmlReader` | Ricostruisce un `GameState` da un documento DOM validato |
| classe | `XmlSchemaValidator` | Valida un documento con uno schema XSD delle risorse |
| classe | `XmlAttributes` | Letture tipizzate degli attributi XML, comuni a SAX e DOM (visibile solo nel package) |

## `ui.javafx`

| Tipo | Nome | Responsabilità |
| --- | --- | --- |
| classe | `RpgApplication` | `Application` JavaFX: costruisce il servizio in `init()`, fuori dal thread della GUI, e apre la finestra |
| classe | `SceneNavigator` | Cambia la schermata mostrata; unica classe che conosce tutte le view; mostra gli errori |
| classe | `MainMenuView` | Menu principale |
| classe | `FleetBuilderView` | Composizione della flotta |
| classe | `DispatchView` | Sala operativa con anteprima del malus |
| classe | `InterventionView` | Intervento a turni; implementa `InterventionListener` |
| classe | `BaseView` | Sosta in base |
| classe | `FleetView` | Schede delle unità, dotazioni, salvataggio |
| classe | `LoadGameView` | Elenco, caricamento ed eliminazione dei salvataggi |
| classe | `ShiftReportView` | Rapporto dell'alba |
| classe | `StatsTable` | Tabella delle statistiche con l'effetto del tratto in verde e rosso |
| classe | `BackgroundTasks` | Esegue salvataggi e caricamenti fuori dal thread JavaFX |
