# Uso dell'intelligenza artificiale (AI)

Questa pagina documenta l'utilizzo di strumenti di intelligenza artificiale durante la progettazione e lo sviluppo di **Il Turno Rosso**.

Gli strumenti AI sono stati utilizzati come supporto al processo di sviluppo, sia per attività di analisi e progettazione sia per la generazione e la revisione di codice.

Il progetto è stato ideato e sviluppato da Matteo Pinna, che ha curato direttamente l'implementazione del software, la realizzazione delle componenti applicative, l'integrazione dei moduli e la verifica del funzionamento complessivo.

Gli strumenti di intelligenza artificiale sono stati utilizzati come supporto durante alcune fasi dello sviluppo, anche attraverso la generazione di proposte di codice successivamente analizzate, valutate e integrate nel progetto.

Questa dichiarazione ha lo scopo di rendere trasparente il contributo degli strumenti utilizzati e distinguere il loro ruolo dalle decisioni e dalle attività di sviluppo personali.

---

## 1. Strumenti utilizzati

|Strumento|Modalità di utilizzo|
|---|---|
|**Claude (Anthropic)**|Analisi dei requisiti, discussione dell'architettura, generazione iniziale di alcune classi e test, revisione del codice, proposte di refactoring e supporto nella risoluzione di problemi tecnici.|
|**Claude Code (Anthropic)**|Interazione con la copia locale del progetto, analisi della struttura dei sorgenti, modifiche al codice, refactoring e supporto alle attività di sviluppo.|
|**Gemini (Google)**|Esplorazione di proposte relative all'ambientazione, alle meccaniche di gioco e ad alcuni aspetti concettuali del progetto.|

## 2. Contributo personale e decisioni progettuali

Le decisioni progettuali e la responsabilità complessiva del progetto sono mie.

In particolare, ho definito e gestito:

- **Ideazione:** il concetto del gioco di ruolo a turni ambientato in una centrale operativa d'emergenza.
    
- **Ambientazione:** il contesto narrativo, la progressione della notte e gli elementi che caratterizzano il gioco.
    
- **Requisiti e funzionalità:** il funzionamento delle chiamate, della flotta, degli interventi, dei pericoli, delle dotazioni e dell'Indice di Crisi.
    
- **Architettura software:** l'organizzazione del progetto, la suddivisione delle responsabilità tra i componenti e le modalità di interazione tra i livelli applicativi.
    
- **Interfaccia grafica:** la scelta di JavaFX e l'organizzazione delle schermate e dei flussi di navigazione.
    
- **Persistenza:** la scelta di XML per il salvataggio e il caricamento delle partite.
    
- **Bilanciamento:** la definizione e la revisione delle statistiche, delle caratteristiche dei mezzi, dei pericoli e delle meccaniche di gioco.
    
- **Valutazione delle proposte AI:** la decisione di accettare, modificare o scartare i suggerimenti ricevuti.
    

Le proposte generate dagli strumenti AI non sono state considerate automaticamente corrette o definitive.

### Implementazione e sviluppo software

Ho curato direttamente lo sviluppo e l'integrazione delle componenti
del software, comprese quelle di cui l'AI ha generato una prima
versione, occupandomi in particolare di:

- organizzazione delle classi Java e revisione di ogni classe prima di inserirla nel progetto;

- definizione delle logiche di gioco e delle regole applicative, e verifica della loro implementazione;

- integrazione tra modello, servizi, persistenza e interfaccia grafica;

- gestione delle dipendenze e della struttura del progetto;

- revisione e adattamento delle implementazioni;

- manutenzione e refactoring del codice durante lo sviluppo.

## 3. Utilizzo dell'AI durante lo sviluppo

L'assistenza AI ha riguardato principalmente le seguenti attività.

### 3.1 Analisi e progettazione

- Discussione dei requisiti funzionali e delle possibili soluzioni implementative.
    
- Valutazione delle responsabilità delle classi e della suddivisione in package.
    
- Confronto su possibili architetture e modalità di interazione tra i componenti.
    
- Analisi di problemi progettuali e valutazione di alternative.
    

### 3.2 Generazione e revisione del codice

- Generazione assistita di alcune implementazioni Java, successivamente esaminate, adattate e integrate nel progetto.
    
- Produzione di proposte per test unitari con JUnit.
    
- Revisione di implementazioni già presenti.
    
- Individuazione di possibili problemi e suggerimenti per correggerli.
    
- Proposte di refactoring e miglioramento della leggibilità e della separazione delle responsabilità.
    

### 3.3 Configurazione e strumenti

- Supporto nella configurazione di Gradle e della Java Toolchain.
    
- Risoluzione di problemi relativi a JavaFX.
    
- Supporto nella configurazione e nell'esecuzione dei test.
    
- Assistenza nell'analisi di errori di compilazione e di esecuzione.
    

### 3.4 Documentazione

- Generazione di bozze per README e Wiki.
    
- Revisione della descrizione delle funzionalità.
    
- Supporto nell'organizzazione della documentazione tecnica.
    

## 4. Verifica e validazione del codice

Il codice prodotto con il supporto degli strumenti AI è stato sottoposto a revisione e verifica prima di essere considerato parte integrante del progetto.

Le attività di controllo hanno incluso:

- Lettura e analisi delle classi prima della loro integrazione.
    
- Adattamento delle implementazioni quando non coerenti con le scelte progettuali.
    
- Compilazione del progetto e verifica della corretta integrazione dei componenti.
    
- Esecuzione dei test automatici JUnit tramite `./gradlew build`.
    
- Prove pratiche dell'applicazione per verificare il comportamento delle funzionalità implementate.
    
- Verifica delle operazioni di salvataggio e caricamento delle partite.
    

L'output generato dall'AI non è stato considerato una garanzia di correttezza: la sua integrazione è stata subordinata alla revisione e alla verifica del comportamento del software.

## 5. Registro delle attività

La tabella seguente riassume le principali attività di sviluppo nelle quali è stato utilizzato il supporto AI.

Le date fanno riferimento ai periodi di sviluppo documentati nella cronologia Git. Non rappresentano necessariamente la data esatta di ogni singola interazione con gli strumenti.

| Periodo                      | Strumento   | Attività                                                                                                                                                        | Contributo e risultato                                                                               |
| ---------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Durante la fase di ideazione | Gemini      | Proposte relative all'ambientazione e alle meccaniche di gioco.                                                                                                 | Le proposte sono state valutate, selezionate e adattate alle caratteristiche del progetto.           |
| 28/10/2026                   | Claude      | Configurazione iniziale del progetto Gradle, JavaFX e JUnit; prime classi del modello (`Stats`, `Gauge`, `Combatant`).                                          | Supporto alla predisposizione della struttura iniziale e alla realizzazione delle prime componenti.  |
| 29/10/2026                   | Claude      | Sviluppo del modello di gioco: unità, flotta, pericoli, manovre, eventi e stato della notte.                                                                    | Supporto alla creazione e alla revisione delle componenti del modello e dei relativi test.           |
| 30–31/10/2026                | Claude      | Motore degli interventi, azioni, comportamenti dei pericoli, progressione delle unità e gestione degli esiti.                                                   | Supporto all'implementazione e alla verifica delle meccaniche di combattimento e progressione.       |
| 05/11/2026                   | Claude      | Composizione della flotta, valutazione dei requisiti, `ScenarioFactory`, `ShiftDirector`, `GameService`, schemi XSD e persistenza XML tramite SAX, DOM e XPath. | Supporto allo sviluppo dei servizi applicativi, alla gestione dei contenuti e alla persistenza.      |
| 11–16/11/2026                | Claude      | Implementazione dell'interfaccia JavaFX, composizione della flotta, sala operativa, interventi, base e rapporto finale.                                         | Supporto allo sviluppo e alla revisione dei componenti grafici e dei relativi flussi applicativi.    |
| 18/11/2026                   | Claude Code | Refactoring dell'interfaccia, caricamento dei contenuti fuori dal thread grafico, separazione di componenti dalle view e test della composition root.           | Supporto alla riorganizzazione del codice e al miglioramento della separazione delle responsabilità. |
| 19/11/2026 | Claude Code | Revisione del codice, correzione di tre bug (intervento con unità già esauste, nominativi duplicati dei rinforzi, pericoli escalating che non infliggevano stress) e taratura dello stress tramite simulazione. | Supporto all'analisi, alla correzione e alla verifica; i valori di bilanciamento sono stati scelti dall'autore. |

Il registro costituisce una sintesi delle principali attività e non una trascrizione integrale delle conversazioni.

## 6. Dichiarazione finale

Il Turno Rosso è un progetto ideato e sviluppato da Matteo Pinna nell'ambito dell'esame di Metodologie di Programmazione.

La progettazione, lo sviluppo, l'integrazione e la verifica del software sono stati curati dall'autore, che ha utilizzato strumenti di intelligenza artificiale come supporto in alcune fasi del lavoro.

Il contributo degli strumenti AI è dichiarato in questa pagina per garantire trasparenza sul processo di realizzazione del progetto.