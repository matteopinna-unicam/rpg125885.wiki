<html>
<body>
<!--StartFragment--><h1><span>Il Turno Rosso</span></h1><p><strong><span>Il Turno Rosso</span></strong><span> è un gioco di ruolo a turni ambientato nella centrale operativa del 112 durante una notte di allerta rossa. È scritto in Java 25 con interfaccia JavaFX, costruito con Gradle e testato con JUnit 5.</span></p><p><span>Il giocatore compone una flotta di mezzi di soccorso (Vigili del Fuoco, 118 e Polizia), sceglie quali unità mandare a ogni chiamata e guida gli interventi a turni contro i pericoli. L'obiettivo è arrivare alle 06:00 senza che l'Indice di Crisi della città raggiunga 100.</span></p><p><strong><span>Ideazione e sviluppo:</span></strong><span> Matteo Pinna (matricola 125885)</span><br><strong><span>Progetto d'esame:</span></strong><span> Metodologie di Programmazione, A.A. 2025/26</span><br><strong><span>Università:</span></strong><span> Università di Camerino</span></p><blockquote><p><span>Enti, luoghi e persone sono generici e immaginari. Il progetto non è affiliato ad alcun ente reale.</span></p></blockquote><div><hr></div><h2><span>Pagine della Wiki</span></h2>
Pagina | Contenuto
-- | --
Regole del gioco | Come si svolge la notte, gli interventi a turni e le formule degli effetti
Contenuti di gioco | Mezzi, manovre, tratti, oggetti, pericoli e chiamate della notte
Architettura | Livelli, package, dipendenze e flusso di una partita
Scelte di progetto | Principi SOLID, design pattern e motivazioni
Estendere il gioco | Cosa modificare per aggiungere mezzi, pericoli, regole o una nuova interfaccia
Persistenza XML | Contenuto letto con SAX, salvataggi con DOM e XPath, validazione XSD
Test | Strategia di test, fixture e casualità controllata
Uso dell'AI | Dichiarazione sull'utilizzo degli strumenti di intelligenza artificiale

<p><span>Per approfondire le scelte architetturali e le modalità di estensione, consulta le pagine dedicate nella Wiki.</span></p><div><hr></div><h2><span>Utilizzo di strumenti di intelligenza artificiale</span></h2><p><span>Durante la progettazione e lo sviluppo sono stati utilizzati strumenti di intelligenza artificiale come supporto per attività di analisi, generazione e revisione del codice, refactoring e documentazione.</span></p><p><span>Il loro utilizzo, insieme alla descrizione del contributo personale e delle modalità di verifica del codice, è documentato nella pagina </span><a href="https://github.com/matteopinna-unicam/rpg125885/wiki/Uso-dell'AI"><span>Uso dell'AI</span></a><span> della Wiki.</span></p><!--EndFragment-->
</body>
</html># Il Turno Rosso

**Il Turno Rosso** è un gioco di ruolo a turni ambientato nella centrale operativa del 112 durante una notte di allerta rossa. È scritto in Java 25 con interfaccia JavaFX, costruito con Gradle e testato con JUnit 5.

Il giocatore compone una flotta di mezzi di soccorso (Vigili del Fuoco, 118 e Polizia), sceglie quali unità mandare a ogni chiamata e guida gli interventi a turni contro i pericoli. L'obiettivo è arrivare alle 06:00 senza che l'Indice di Crisi della città raggiunga 100.

**Ideazione e sviluppo:** Matteo Pinna  
**Progetto d'esame:** Metodologie di Programmazione, A.A. 2025/26  
**Università:** Università di Camerino

> Enti, luoghi e persone sono generici e immaginari. Il progetto non è affiliato ad alcun ente reale.

---

## Pagine della Wiki

| Pagina | Contenuto |
|---|---|
| Regole del gioco | Come si svolge la notte, gli interventi a turni e le formule degli effetti |
| Contenuti di gioco | Mezzi, manovre, tratti, oggetti, pericoli e chiamate della notte |
| Architettura | Livelli, package, dipendenze e flusso di una partita |
| Scelte di progetto | Principi SOLID, design pattern e motivazioni |
| Estendere il gioco | Cosa modificare per aggiungere mezzi, pericoli, regole o una nuova interfaccia |
| Persistenza XML | Contenuto letto con SAX, salvataggi con DOM e XPath, validazione XSD |
| Test | Strategia di test, fixture e casualità controllata |
| Uso dell'AI | Dichiarazione sull'utilizzo degli strumenti di intelligenza artificiale |

La documentazione completa è disponibile nella [[Wiki del progetto](https://github.com/matteopinna-unicam/rpg125885/wiki)](https://github.com/matteopinna-unicam/rpg125885/wiki).

---

## Tecnologie utilizzate

| Tecnologia | Utilizzo |
|---|---|
| Java 25 | Linguaggio di programmazione |
| JavaFX 25 | Interfaccia grafica |
| Gradle 9.8.2 | Build automation e gestione delle dipendenze |
| JUnit 5 | Test automatici |
| XML / XSD | Struttura dei contenuti e validazione |
| SAX / DOM / XPath | Lettura, salvataggio e gestione dei documenti XML |

---

## Avvio rapido

### Prerequisiti

È necessario un JDK 17 o successivo per avviare Gradle. Il wrapper scarica automaticamente Java 25 al primo avvio tramite il plugin Foojay (è necessaria una connessione Internet).

Non è necessario installare Gradle: il repository include il wrapper.

### Clonare il repository

```bash
git clone https://github.com/matteopinna-unicam/rpg125885.git
cd rpg125885
```

### Compilazione e test

```bash
./gradlew build
```

Il comando esegue la compilazione del progetto e i test automatici.

### Esecuzione

```bash
./gradlew run
```

Su Windows utilizzare il wrapper `.bat`:

- **Prompt dei comandi:** `gradlew.bat build` e `gradlew.bat run`
- **PowerShell:** `.\gradlew.bat build` e `.\gradlew.bat run`

I salvataggi vengono scritti in `~/.rpg125885/saves/`, cioè nella cartella home dell'utente.

---

## Requisiti del progetto in sintesi

| Requisito | Implementazione |
|---|---|
| Gioco di ruolo a turni con progressione | `engine.intervention`, `engine.progression` |
| Interfaccia grafica | `ui.javafx` (JavaFX 25) |
| Persistenza su file | `persistence.xml` (XML validato con XSD) |
| Contenuto separato dal codice | `src/main/resources/content/*.xml` |
| Estendibilità | Interfacce `VehicleType`, `HazardBehavior`, `RequirementPolicy`, `LevelCurve`, `GameRepository` e altre |
| Test automatici | `src/test/java`, oltre 200 test JUnit |

Per approfondire le scelte architetturali e le modalità di estensione, consulta le pagine dedicate nella Wiki.

---

## Utilizzo di strumenti di intelligenza artificiale

Durante la progettazione e lo sviluppo sono stati utilizzati strumenti di intelligenza artificiale come supporto per attività di analisi, generazione e revisione del codice, refactoring e documentazione.

Il loro utilizzo, insieme alla descrizione del contributo personale e delle modalità di verifica del codice, è documentato nella pagina [[Uso dell'AI](https://github.com/matteopinna-unicam/rpg125885/wiki/Uso-dell'AI)](https://github.com/matteopinna-unicam/rpg125885/wiki/Uso-dell'AI) della Wiki.