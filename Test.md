# Test

Il progetto include una suite di test automatici basata su **JUnit 6**. I test si trovano in `src/test/java` e seguono la stessa struttura di package del codice applicativo, così da rendere semplice individuare i test associati a ciascun componente.

La suite comprende **oltre 200 test** e può essere eseguita tramite Gradle:

```bash
./gradlew test
```

Il comando `./gradlew build` esegue i test insieme alle altre attività previste dalla build.

Al termine dell'esecuzione, il report HTML è disponibile in:

```text
build/reports/tests/test/index.html
```

## Aree coperte

I test verificano i componenti principali del modello, le regole di gioco, la progressione, la gestione della notte, i contenuti, la persistenza e l'integrazione tra i livelli applicativi.

| Area | Classi di test | Verifiche principali |
| --- | --- | --- |
| **Modello** | `StatsTest`, `GaugeTest`, `UnitTest`, `FleetTest`, `HazardTest`, `InterventionTypeTest`, `InventoryTest`, `SupplyTest`, `ManeuverTest`, `CrisisIndexTest`, `GameStateTest`, `ShiftReportTest` | Limiti dei contatori; statistiche effettive in base a livelli, tratti e dotazioni; inventario; manovre; Indice di Crisi; rapporto finale |
| **Regole** | `StandardEffectCalculatorTest` | Formule di riduzione, stress e recupero; intervento esemplare; riparo; efficacia |
| **Interventi** | `InterventionTest`, `ReadinessTurnOrderTest`, `BehaviorTest` | Ordine dei turni; conclusione per successo, esaurimento o esaurimento dei round; comportamenti dei pericoli |
| **Progressione** | `ProgressionServiceTest` | Divisione dell'esperienza; salite di livello multiple; moltiplicatori dei tratti |
| **Notte** | `FleetBuilderTest`, `ProportionalMalusPolicyTest`, `ScenarioFactoryTest`, `ShiftDirectorTest` | Budget; malus sui requisiti; scelte narrative; assegnazioni; occupazione delle unità; base; vittoria e sconfitta |
| **Contenuti** | `ContentRegistryTest`, `XmlContentCatalogTest` | Registri; lettura dei file XML reali; gestione di id duplicati o inesistenti |
| **Persistenza** | `XmlSchemaValidatorTest`, `XmlGameRepositoryTest` | Validazione XSD; salvataggio e ricaricamento completo; slot non validi o danneggiati |
| **Servizio** | `GameServiceTest` | Operazioni della facciata; controllo che il salvataggio sia consentito solo tra le fasi |
| **Integrazione** | `AppContextTest` | Collegamento tra contenuti, motore e servizio tramite la composition root; simulazione completa di una chiamata |

## Tecniche di test

### Casualità controllata

Le formule di gioco utilizzano `RandomSource`, evitando di dipendere direttamente da `java.util.Random`. Nei test viene impiegato `ScriptedRandom`, che restituisce in sequenza i valori predisposti e, una volta esauriti, ripete l'ultimo valore.

Per i test che richiedono un comportamento neutro viene utilizzato il valore `0,5`: corrisponde a un fattore di variazione pari a 1 e non attiva un intervento esemplare. In questo modo i risultati attesi possono essere calcolati manualmente e confrontati con quelli ottenuti.

### Fixture condivise

Le fixture `InterventionFixture`, `DispatchFixture` e `PersistenceFixture` centralizzano la costruzione degli oggetti necessari ai test, come unità, pericoli, chiamate e cataloghi.

Il loro utilizzo evita di ripetere la stessa configurazione in molti test e permette a ciascun caso di concentrarsi sul comportamento che intende verificare.

### File temporanei

I test relativi alla persistenza utilizzano `@TempDir`, funzionalità di JUnit che mette a disposizione directory temporanee. Le operazioni di lettura e scrittura non intervengono quindi sulla cartella reale dei salvataggi dell'utente.

### Orologio controllato

`XmlGameRepository` riceve un `Clock` come dipendenza. Nei test è così possibile utilizzare un orologio fisso e verificare le date dei salvataggi senza dipendere dall'ora effettiva in cui viene eseguita la suite.

### Verifica dei casi di errore

La suite non si limita ai percorsi di esecuzione corretti. Comprende anche casi che verificano la gestione di condizioni non valide, tra cui:

- valori fuori dagli intervalli ammessi;
- azioni eseguite fuori dal proprio turno;
- assegnazioni non valide;
- file XML che non rispettano lo schema;
- slot di salvataggio non validi o danneggiati.

Questi test servono a verificare che le condizioni errate vengano intercettate e gestite attraverso i meccanismi previsti dal progetto.

## Limiti della copertura

Le classi JavaFX del package `ui.javafx` non dispongono di test automatici. L'interfaccia è stata verificata manualmente attraverso sessioni di gioco.

La logica applicativa è invece concentrata principalmente in `GameService` e nel motore di gioco, componenti coperti dalla suite automatica. La UI mantiene quindi un ruolo prevalentemente di presentazione e delega a questi componenti le operazioni e le regole applicative.

