# Limiti noti e sviluppi futuri

Questa pagina elenca i limiti attuali del progetto, cioè le scelte che semplificano l'implementazione e i punti in cui il codice potrebbe essere migliorato. Per ciascuno è indicata una possibile evoluzione.

## Limiti di gioco

| Limite | Motivo | Possibile evoluzione |
| --- | --- | --- |
| **Una sola notte giocabile.** `GameService` avvia sempre il turno `red_shift` (costante `SHIFT_ID`) | È il contenuto previsto per il progetto | Caricare più turni (un file XML per turno) e farli scegliere nel menu iniziale; `ContentCatalog.shift(id)` cerca già i turni per id |
| **Salvataggio solo tra una fase e l'altra** | Evita di salvare lo stato interno di un intervento (coda dei turni, effetti di riparo, unità in attesa) | Serializzare anche l'intervento in corso, con un'estensione di `savegame.xsd` |
| **Mezzi e manovre definiti in Java** | Ogni mezzo ha manovre con effetti diversi e il comportamento è più chiaro nel codice | Descrivere in XML anche le manovre basate sulle tre classi esistenti (intervento, recupero, riparo) |
| **Rifornimenti iniziali e pacchetto di rifornimento nel codice** (`GameService`) | Sono pochi valori legati alla notte attuale | Spostarli in `shift.xml`, così ogni turno può avere i propri |
| **Nessuna difficoltà selezionabile** | Budget, Indice di Crisi iniziale e malus sono costanti | Raccogliere questi parametri in un oggetto di configurazione scelto all'avvio |

## Limiti tecnici

| Limite | Conseguenza | Possibile evoluzione |
| --- | --- | --- |
| **L'id del comportamento dei pericoli non è controllato all'avvio.** Lo schema accetta qualsiasi testo e il catalogo non conosce il `BehaviorRegistry` | Un id sbagliato in `hazards.xml` causa un errore solo quando quel pericolo deve agire | In `AppContext`, dopo aver creato catalogo e registro, verificare che ogni `behaviorId` dei pericoli sia registrato |
| **Elisoccorso riconosciuto per id.** `ShiftDirector` confronta il tipo con `"air_ambulance"` per applicare il limite di un uso per notte | Un altro mezzo con lo stesso vincolo richiederebbe di modificare `ShiftDirector` | Aggiungere a `VehicleType` un metodo come `usesPerNight()` |
| **Interfaccia grafica senza test automatici** | Le view sono verificate solo giocando | Test con TestFX; il rischio è contenuto perché la logica sta in `GameService` e nel motore, che sono testati |