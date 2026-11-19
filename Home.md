# Il Turno Rosso

**Il Turno Rosso** è un gioco di ruolo a turni ambientato nella centrale operativa del 112 durante una notte di allerta rossa. È scritto in Java 25, utilizza JavaFX per l'interfaccia grafica, Gradle per la build e JUnit 6 per i test automatici.

Il giocatore compone una flotta di mezzi di soccorso (Vigili del Fuoco, 118 e Polizia), sceglie quali unità assegnare a ogni chiamata e guida gli interventi a turni contro i pericoli. L'obiettivo è arrivare alle 06:00 senza che l'Indice di Crisi della città raggiunga 100.

**Ideazione e sviluppo:** Matteo Pinna (matricola 125885)  
**Progetto d'esame:** Metodologie di Programmazione, A.A. 2025/26  
**Università:** Università di Camerino

> Enti, luoghi e persone sono generici e immaginari. Il progetto non è affiliato ad alcun ente reale.

---

## Documentazione

La documentazione completa è disponibile nella [Wiki del progetto](https://github.com/matteopinna-unicam/rpg125885/wiki).

| Pagina | Contenuto |
| --- | --- |
| [Regole del gioco](https://github.com/matteopinna-unicam/rpg125885/wiki/Regole-del-gioco) | Svolgimento della notte, interventi a turni e formule degli effetti |
| [Contenuti di gioco](https://github.com/matteopinna-unicam/rpg125885/wiki/Contenuti-di-gioco) | Mezzi, manovre, tratti, oggetti, pericoli e chiamate della notte |
| [Architettura](https://github.com/matteopinna-unicam/rpg125885/wiki/Architettura) | Livelli, package, dipendenze e flusso di una partita |
| [Classi e responsabilità](https://github.com/matteopinna-unicam/rpg125885/wiki/Classi-e-responsabilità) | Responsabilità di ogni classe, interfaccia, record ed enum |
| [Diagrammi UML](https://github.com/matteopinna-unicam/rpg125885/wiki/Diagrammi-UML) | Gerarchie e collaborazioni principali in diagrammi delle classi |
| [Scelte di progetto](https://github.com/matteopinna-unicam/rpg125885/wiki/Scelte-di-progetto) | Principi SOLID, design pattern e motivazioni progettuali |
| [Estendere il gioco](https://github.com/matteopinna-unicam/rpg125885/wiki/Estendere-il-gioco) | Come aggiungere mezzi, pericoli, regole o una nuova interfaccia |
| [Persistenza XML](https://github.com/matteopinna-unicam/rpg125885/wiki/Persistenza-XML) | Contenuti letti con SAX, salvataggi con DOM e XPath, validazione XSD |
| [Test](https://github.com/matteopinna-unicam/rpg125885/wiki/Test) | Strategia di test, fixture e casualità controllata |
| [Limiti noti](https://github.com/matteopinna-unicam/rpg125885/wiki/Limiti-noti) | Limiti attuali del progetto e possibili evoluzioni |
| [Uso dell'AI](https://github.com/matteopinna-unicam/rpg125885/wiki/Uso-dell'AI) | Dichiarazione sull'utilizzo degli strumenti di intelligenza artificiale |

---

## Tecnologie utilizzate

| Tecnologia | Utilizzo |
| --- | --- |
| Java 25 | Linguaggio di programmazione |
| JavaFX 25 | Interfaccia grafica |
| Gradle 9.8.2 | Automazione della build e gestione delle dipendenze |
| JUnit 6 | Test automatici |
| XML / XSD | Struttura dei contenuti e validazione |
| SAX / DOM / XPath | Lettura, salvataggio e interrogazione dei documenti XML |

---

## Avvio rapido

### Prerequisiti

È necessario un JDK 17 o successivo per avviare Gradle. Il wrapper scarica automaticamente Java 25 al primo avvio tramite il plugin Foojay; per questa operazione è necessaria una connessione Internet.

Non è necessario installare Gradle: il repository include il Gradle Wrapper.

### Clonare il repository

```bash
git clone https://github.com/matteopinna-unicam/rpg125885.git
cd rpg125885
```

### Compilazione e test

```bash
./gradlew build
```

Il comando compila il progetto ed esegue i test automatici.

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
| --- | --- |
| Gioco di ruolo a turni con progressione | `engine.intervention`, `engine.progression` |
| Interfaccia grafica | `ui.javafx` (JavaFX 25) |
| Persistenza su file | `persistence.xml` (XML validato con XSD) |
| Contenuto separato dal codice | `src/main/resources/content/*.xml` |
| Estendibilità | Interfacce `VehicleType`, `HazardBehavior`, `RequirementPolicy`, `LevelCurve`, `GameRepository` e altre |
| Test automatici | `src/test/java`, oltre 200 test JUnit |

Per i dettagli sulle responsabilità dei componenti e sulle possibilità di estensione, consulta le pagine [Architettura](https://github.com/matteopinna-unicam/rpg125885/wiki/Architettura) e [Estendere il gioco](https://github.com/matteopinna-unicam/rpg125885/wiki/Estendere-il-gioco).

---

## Utilizzo di strumenti di intelligenza artificiale

Durante la progettazione e lo sviluppo sono stati utilizzati strumenti di intelligenza artificiale come supporto per attività di analisi, generazione e revisione del codice, refactoring e documentazione.

Gli strumenti utilizzati, il contributo personale e le modalità di verifica del codice sono descritti nella pagina [Uso dell'AI](https://github.com/matteopinna-unicam/rpg125885/wiki/Uso-dell'AI) della Wiki.
