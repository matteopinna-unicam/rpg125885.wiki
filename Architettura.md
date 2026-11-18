<html>
<body>
<!--StartFragment--><h1><span>Architettura</span></h1><p><span>Il codice è organizzato secondo un'architettura </span><strong><span>a livelli</span></strong><span>, nella quale ogni componente dipende esclusivamente dai livelli sottostanti. Questa separazione mantiene il dominio indipendente dai dettagli implementativi: il modello non conosce il motore di gioco, il motore non dipende dalla persistenza e soltanto il livello dell'interfaccia grafica utilizza JavaFX.</span></p><p><span>Il package radice del progetto è </span><code><span>it.unicam.cs.mpgc.rpg125885</span></code><span>.</span></p><h2><span>Panoramica dei livelli</span></h2><pre><code><span>flowchart TD
    app["app&lt;br/&gt;composition root"] --&gt; ui
    app --&gt; service
    ui["ui.javafx&lt;br/&gt;interfaccia JavaFX"] --&gt; service
    service["service&lt;br/&gt;GameService"] --&gt; engine
    service --&gt; persistence
    persistence["persistence&lt;br/&gt;XML: SAX, DOM, XPath, XSD"] --&gt; content
    engine["engine&lt;br/&gt;regole e logica di gioco"] --&gt; content
    content["content&lt;br/&gt;cataloghi e registri"] --&gt; model
    engine --&gt; model
    persistence --&gt; model
    model["model&lt;br/&gt;dominio del gioco"]</span></code></pre><p><span>Le dipendenze tra i package sono state verificate analizzando gli </span><code><span>import</span></code><span> del codice. In particolare, </span><code><span>model</span></code><span> non importa classi appartenenti ad altri package del progetto: costituisce quindi il livello più indipendente dell'architettura.</span></p><h2><span>I package</span></h2><h3><code><span>model</span></code><span> — Il dominio</span></h3><p><span>Contiene le entità e i valori che rappresentano il dominio del gioco. Le classi di questo livello descrivono lo stato e le caratteristiche degli oggetti, senza occuparsi della persistenza o dell'interfaccia grafica.</span></p>
Sotto-package | Contenuto
-- | --
model.fleet | Combatant (astratta), Unit, Fleet, Stats, Gauge, Trait, Agency, l'interfaccia VehicleType e i sei mezzi concreti
model.hazard | Hazard, HazardTemplate (dati letti dall'XML), InterventionType
model.maneuver | Usable, Maneuver, AbstractManeuver, manovre di intervento, recupero e riparo, TargetScope e Targets
model.item | Item, Gear (dotazioni), Supply con ToolSupply e RecoverySupply, Inventory
model.combat | Contratti EffectCalculator ed EffectApplier, eventi InterventionEvent (interfaccia sealed) e InterventionListener
model.shift | Shift, Phase, Scenario, Requirements, Decision, Reward, CrisisIndex, GameState, ShiftReport

<p><span>Le view utilizzano </span><code><span>GameService</span></code><span> per richiedere le operazioni di gioco e accedono alle classi del modello necessarie per rappresentare i dati ricevuti. Non gestiscono direttamente la persistenza né implementano le regole del motore.</span></p><h3><code><span>app</span></code><span> — Avvio e composizione dell'applicazione</span></h3><p><span>Il package </span><code><span>app</span></code><span> contiene i componenti necessari all'avvio e alla configurazione dell'applicazione.</span></p><ul><li><p><code><strong><span>AppContext</span></strong></code><span>: rappresenta la </span><em><span>composition root</span></em><span>, ovvero il punto in cui vengono selezionate le implementazioni concrete delle dipendenze e vengono collegati i diversi componenti dell'applicazione.</span></p></li><li><p><code><strong><span>Main</span></strong></code><span>: avvia l'applicazione e passa a </span><code><span>RpgApplication</span></code><span> una factory per la creazione di </span><code><span>GameService</span></code><span> tramite </span><code><span>AppContext</span></code><span>.</span></p></li></ul><p><span>Questa organizzazione evita che la UI dipenda direttamente dalla composition root: l'interfaccia riceve una factory e non deve conoscere i dettagli della configurazione interna.</span></p><h2><span>Flusso di una partita</span></h2><p><span>Il diagramma seguente mostra la collaborazione tra interfaccia grafica, servizio applicativo e motore durante una partita, dalla creazione di un nuovo turno fino alla conclusione di un intervento.</span></p><pre><code><span>sequenceDiagram
    participant UI as View JavaFX
    participant S as GameService
    participant D as ShiftDirector
    participant F as ScenarioFactory
    participant I as Intervention

    UI-&gt;&gt;S: startNewGame(builder)
    S-&gt;&gt;D: new ShiftDirector(GameState)

    UI-&gt;&gt;S: preview / assign(chiamata, unità)
    S-&gt;&gt;D: RequirementPolicy.assess

    UI-&gt;&gt;S: beginIntervention(scelta)
    S-&gt;&gt;D: begin
    D-&gt;&gt;F: create(chiamata, scelta, unità, efficacia)
    F--&gt;&gt;UI: Intervention

    UI-&gt;&gt;I: addListener(view), start()

    loop Un turno per unità
        UI-&gt;&gt;I: submit(azione)
        I--&gt;&gt;UI: eventi (onEvent)
    end

    UI-&gt;&gt;S: finishIntervention()
    S-&gt;&gt;D: Indice di Crisi, esperienza, premio, registro

    UI-&gt;&gt;S: closePhase() / applyBase(opzione)</span></code></pre><p><span>Il flusso si articola in quattro passaggi:</span></p><ol start="1"><li><p><strong><span>Preparazione dell'intervento.</span></strong><span> La view richiede al servizio di preparare l'intervento. Il </span><code><span>ShiftDirector</span></code><span> coordina l'operazione, mentre la </span><code><span>RequirementPolicy</span></code><span> valuta l'efficacia delle unità assegnate. La </span><code><span>ScenarioFactory</span></code><span> utilizza i dati ricevuti per costruire l'intervento.</span></p></li><li><p><strong><span>Avvio e gestione dei turni.</span></strong><span> La view si registra come listener dell'</span><code><span>Intervention</span></code><span> e avvia il combattimento. Il motore gestisce autonomamente i turni dei pericoli e si ferma quando deve agire un'unità controllata dal giocatore.</span></p></li><li><p><strong><span>Esecuzione delle azioni.</span></strong><span> La view invia al motore l'azione scelta dal giocatore tramite </span><code><span>submit()</span></code><span>. L'intervento produce eventi attraverso </span><code><span>InterventionListener</span></code><span>, che la view utilizza per aggiornare il registro e rappresentare gli effetti delle azioni.</span></p></li><li><p><strong><span>Conclusione e avanzamento.</span></strong><span> Quando l'intervento termina, la view richiede a </span><code><span>GameService</span></code><span> di finalizzarlo. Il </span><code><span>ShiftDirector</span></code><span> applica le conseguenze previste, tra cui aggiornamento dell'Indice di Crisi, assegnazione dell'esperienza, gestione delle ricompense e registrazione dell'esito. Al termine della fase, il servizio gestisce la chiusura e l'eventuale sosta in base prima di passare alla fase successiva.</span></p></li></ol><h2><span>Principi architetturali</span></h2><p><span>L'organizzazione del progetto si basa su alcuni principi:</span></p><ul><li><p><strong><span>Separazione delle responsabilità:</span></strong><span> ogni package ha un compito specifico e delimitato.</span></p></li><li><p><strong><span>Indipendenza del dominio:</span></strong><span> il modello non dipende dai livelli applicativi o infrastrutturali.</span></p></li><li><p><strong><span>Dipendenza da contratti:</span></strong><span> componenti come </span><code><span>GameRepository</span></code><span>, </span><code><span>VehicleType</span></code><span> e </span><code><span>EffectCalculator</span></code><span> permettono di separare le interfacce dalle implementazioni concrete.</span></p></li><li><p><strong><span>Centralizzazione della configurazione:</span></strong><span> </span><code><span>AppContext</span></code><span> raccoglie la composizione delle dipendenze.</span></p></li><li><p><strong><span>Separazione tra interfaccia e logica:</span></strong><span> JavaFX si occupa della presentazione e dell'interazione con il giocatore, mentre le regole rimangono nel motore.</span></p></li></ul><p><span>Queste scelte rendono il progetto più semplice da testare, estendere e mantenere, limitando l'impatto delle modifiche a un singolo componente sui livelli che non ne dipendono direttamente.</span></p><!--EndFragment-->
</body>
</html>