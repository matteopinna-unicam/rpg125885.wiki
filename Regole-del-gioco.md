# Regole del gioco

**Il Turno Rosso** è un gioco di ruolo strategico a turni ambientato in una centrale operativa del 112 durante una notte di allerta rossa. Il giocatore gestisce una flotta di soccorso, assegna le unità alle emergenze e affronta i pericoli durante gli interventi.

L'obiettivo è superare la notte, dalle **22:00 alle 06:00**, risolvendo le chiamate e mantenendo l'**Indice di Crisi** della città sotto la soglia di sconfitta.

## 1. Preparazione della partita

### 1.1 Composizione della flotta

All'inizio della partita il giocatore compone la flotta scegliendo i mezzi disponibili entro un **budget di 12 punti**.

La flotta deve rispettare due vincoli:

- deve essere composta da almeno **4 unità**;
- il costo complessivo dei mezzi non può superare **12 punti**.

Ogni unità dispone di un mezzo, di un capo-equipaggio e di un tratto caratteriale. Il tipo di mezzo determina le statistiche di base, il tipo principale di intervento e le manovre disponibili. Il nominativo dell'unità viene assegnato automaticamente in base al tipo di mezzo (ad esempio "Autoscala 1", "Autoscala 2"). Viene usato il numero libero più basso: togliendo un’unità durante la composizione, il suo numero torna disponibile.

### 1.2 Inventario iniziale

La partita inizia con le seguenti risorse:

| Oggetto | Quantità |
| --- | ---: |
| Barretta energetica | 3 |
| Kit di ripristino | 2 |
| Estintore | 1 |

L'inventario viene utilizzato durante gli interventi e può essere reintegrato attraverso i premi delle chiamate o la sosta alla base.

## 2. Unità e statistiche

Ogni unità possiede sette statistiche:

| Statistica | Funzione |
| --- | --- |
| **Resistenza** | Rappresenta la condizione dell'unità e la sua capacità di sostenere lo stress durante gli interventi. A 0 l'unità è esausta |
| **Risorse** | Determina la disponibilità di risorse per utilizzare le manovre |
| **Tecnica** | Contribuisce agli interventi di tipo tecnico |
| **Medicina** | Contribuisce agli interventi di tipo sanitario e ai recuperi di Resistenza |
| **Coordinamento** | Contribuisce agli interventi di coordinamento e ai recuperi di Risorse |
| **Sangue freddo** | Riduce lo stress subito dall'unità |
| **Prontezza** | Determina l'iniziativa dell'unità durante gli interventi |

Le statistiche effettive sono calcolate combinando il valore base del mezzo con la progressione, il tratto caratteriale e le dotazioni equipaggiate:

```math
\text{Statistica effettiva} = \text{valore base} + \text{crescita prevista} \times (\text{livello} - 1) + \text{bonus del tratto} + \text{bonus delle dotazioni}
```

Di conseguenza, il livello 1 non aggiunge crescita alla statistica base; i livelli successivi applicano gli incrementi previsti dal tipo di mezzo.

## 3. Struttura della notte

La partita si sviluppa attraverso fasi orarie successive, dalle 22:00 alle 06:00.

| Orario | Fase | Chiamate |
| --- | --- | ---: |
| 22:00 | Prima fase di chiamate | 2 |
| 23:00 | Seconda fase di chiamate | 2 |
| 00:00 | Terza fase di chiamate | 2 |
| 01:00 | Quarta fase di chiamate | 2 |
| 02:00 | Sosta alla base | — |
| 03:00 | Quinta fase di chiamate | 3 |
| 04:00 | Sesta fase di chiamate | 2 |
| 05:00 | Settima fase di chiamate | 2 |
| 06:00 | Chiamata finale | 1 |

L'**Indice di Crisi** parte da **20**. Se raggiunge **100**, la partita termina subito con una sconfitta, in qualunque fase.

### 3.1 Sala operativa e assegnazione delle unità

Per ogni chiamata il giocatore seleziona le unità da inviare. Nelle chiamate ordinarie è possibile assegnare fino a **3 unità**; nella chiamata finale delle 06:00 il limite sale a **4 unità**.

Una stessa unità non può essere assegnata contemporaneamente a più chiamate. Inoltre, un'unità ancora occupata da un intervento precedente non può essere selezionata.

Ogni chiamata può indicare requisiti operativi, come un numero minimo di unità di un determinato ente o la presenza di uno specifico mezzo. Il mancato rispetto dei requisiti riduce l'efficacia dell'intervento.

### 3.2 Requisiti non soddisfatti

Per ogni requisito mancante, l'efficacia dell'intervento subisce una riduzione del **20%**.

La riduzione complessiva non può portare l'efficacia sotto il **40%**: anche in presenza di più requisiti mancanti, il malus è quindi limitato a questa soglia minima.

La verifica dei requisiti considera sia gli enti richiesti sia gli eventuali tipi di mezzo specifici indicati dalla chiamata. Prima di confermare l'assegnazione, l'anteprima mostra i requisiti mancanti e l'efficacia risultante.

### 3.3 Scelte narrative

Alcune chiamate propongono una scelta narrativa che modifica le condizioni dell'intervento.

Le decisioni possono influenzare:

- la gravità iniziale dei pericoli, in percentuale;
- il numero di round disponibili;
- lo stress iniziale inflitto a tutte le unità.

In generale, una scelta rapida può comportare un maggiore stress, mentre una scelta più prudente può costare un round. Gli effetti specifici dipendono dalla decisione prevista nella chiamata.

## 4. Esito delle chiamate e disponibilità delle unità

Una chiamata può concludersi in tre modi:

- **Risolta:** i pericoli vengono affrontati con successo. L'Indice di Crisi diminuisce di **5 punti**, viene assegnata esperienza alle unità attive e può essere ottenuto il premio previsto (un oggetto o un'unità di rinforzo).
- **Fallita:** l'intervento non viene completato. L'Indice di Crisi aumenta della penalità di fallimento prevista dalla chiamata.
- **Ignorata:** la chiamata non viene affrontata. L'Indice di Crisi aumenta della penalità prevista per le chiamate ignorate.

Le unità inviate a un intervento possono rimanere occupate per le fasi successive, secondo il valore di occupazione previsto dalla chiamata. Un'unità esausta recupera il **30% della Resistenza** e richiede una fase aggiuntiva prima di tornare disponibile.

## 5. Sosta alla base — ore 02:00

Alle 02:00 non vengono generate chiamate: il giocatore sceglie una delle due attività disponibili per tutta la flotta.

### 5.1 Riposo

Il riposo:

- ripristina al massimo la Resistenza delle unità;
- ripristina al massimo le Risorse delle unità;
- rende disponibili tutte le unità.

### 5.2 Rifornimento

Il rifornimento assegna:

| Oggetto | Quantità |
| --- | ---: |
| Barretta energetica | 2 |
| Kit di ripristino | 2 |
| Estintore | 1 |
| Defibrillatore | 1 |

Inoltre, il rifornimento ripristina il **25% della Resistenza** di ogni unità.

### 5.3 Tra una fase e l'altra

Solo tra una fase e l'altra, quando non ci sono assegnazioni né interventi in corso, è possibile:

- equipaggiare o rimuovere le dotazioni delle unità;
- salvare la partita.

## 6. Interventi a turni

Le chiamate vengono risolte attraverso interventi a turni. Ogni intervento mette le unità assegnate contro uno o più pericoli, ciascuno dotato di gravità, ritmo, stress e comportamento.

L'obiettivo è ridurre a zero la gravità di tutti i pericoli prima che le unità si esauriscano o terminino i round disponibili.

### 6.1 Ordine dei turni

All'inizio di ogni round l'ordine di intervento è determinato dall'iniziativa:

- per le unità viene utilizzata la statistica **Prontezza**;
- per i pericoli viene utilizzato il valore **Ritmo**.

I partecipanti agiscono in ordine decrescente di iniziativa. In caso di parità, le unità agiscono prima dei pericoli.

### 6.2 Azioni disponibili

Durante il proprio turno, un'unità può utilizzare una delle azioni disponibili.

| Azione | Costo | Effetto |
| --- | --- | --- |
| **Intervieni** | Gratuita | Applica un intervento con potenza 1,0, utilizzando il tipo principale del mezzo |
| **Manovra** | Risorse (variabile) | Applica l'effetto specifico della manovra: riduzione della gravità, recupero o riparo |
| **Consumabile** | Un oggetto | Utilizza un elemento dell'inventario per applicarne l'effetto |
| **Al riparo** | Gratuita | Dimezza lo stress subito fino al turno successivo dell'unità |

Le manovre avanzate si sbloccano al raggiungimento del **livello 3**. Le manovre disponibili e i relativi costi dipendono dal tipo di mezzo.

### 6.3 Comportamento dei pericoli

I pericoli possono adottare tre comportamenti:

| Comportamento | Descrizione |
| --- | --- |
| **Costante (`steady`)** | Infligge stress all'unità con meno Resistenza |
| **In crescita (`escalating`)** | Se nessuna unità lo ha affrontato dall’inizio del round precedente, si aggrava: gravità attuale e gravità massima aumentano del suo valore di aggravamento. Altrimenti infligge stress a un’unità casuale. Conta anche il round in corso: se agisce dopo un’unità che lo ha già affrontato, infligge stress invece di aggravarsi. |
| **Diffuso (`spreading`)** | Infligge stress a tutte le unità contemporaneamente; l'effetto applicato a ciascuna unità è pari al 60% dello stress previsto |

Il comportamento determina quindi come il pericolo reagisce durante il proprio turno e influenza la priorità con cui conviene affrontarlo.

### 6.4 Conclusione dell'intervento

L'intervento ha esito positivo quando la gravità di tutti i pericoli raggiunge zero.

L'intervento termina invece con un fallimento quando:

- tutte le unità assegnate sono esauste;
- sono terminati i round disponibili.

## 7. Calcolo degli effetti

Gli effetti delle azioni sono calcolati da `StandardEffectCalculator`. Le formule combinano le statistiche dell'unità, la potenza dell'azione, i modificatori del pericolo, l'efficacia dell'assegnazione e una componente casuale.

### 7.1 Fattore casuale

La riduzione della gravità e lo stress subito applicano un fattore casuale compreso tra **0,9 e 1,1**. I recuperi non hanno componente casuale.

Questo introduce una variazione contenuta nei risultati, evitando che ogni azione produca sempre lo stesso valore. Ogni effetto calcolato vale almeno **1**; il valore effettivamente applicato rispetta poi i limiti dei contatori (ad esempio la Resistenza non supera il massimo).

### 7.2 Riduzione della gravità

La riduzione della gravità di un pericolo dipende da:

- la statistica pertinente al tipo di intervento: Tecnica, Medicina o Coordinamento;
- la potenza dell'azione;
- il modificatore specifico del pericolo per quel tipo di intervento;
- l'efficacia dell'assegnazione (da 0,4 a 1,0);
- il fattore casuale.

```math
\text{Riduzione} = \max\left(1,\ \text{Statistica} \times \text{Potenza} \times \text{Modificatore del pericolo} \times \text{Efficacia}\right) \times \text{Fattore casuale} \times \text{Moltiplicatore esemplare}
```

Il moltiplicatore esemplare vale **1,5** quando l'intervento è **esemplare**, cosa che accade con probabilità del **10%**, e **1** negli altri casi.

Le manovre che ignorano le resistenze considerano il modificatore del pericolo **almeno pari a 1**: un modificatore sfavorevole (ad esempio 0,4) sale a 1, mentre uno favorevole (ad esempio 1,5) resta invariato.

Contro i pericoli **in quota** alcune manovre usano una potenza diversa: ad esempio il Soccorso in quota dell'Autoscala passa da 0,8 a 2,0.

### 7.3 Stress subito

Lo stress subito da un'unità dipende dallo stress del pericolo e dal Sangue freddo dell'unità.

La riduzione dovuta al Sangue freddo viene applicata prima del fattore casuale. Se l'unità è al riparo, lo stress viene dimezzato.

```math
\text{Stress subito} = \max\left(1,\ \text{Stress del pericolo} - \frac{\text{Sangue freddo}}{2}\right) \times \text{Fattore casuale} \times \text{Modificatore riparo}
```

Il modificatore riparo vale **0,5** quando l'unità è al riparo e **1** negli altri casi.

### 7.4 Recupero

Gli effetti di recupero dipendono dalla statistica pertinente, dalla potenza dell'azione e dal moltiplicatore di recupero del tratto caratteriale (1,2 per il tratto **Empatico**, 1 per gli altri).

```math
\text{Recupero} = \text{Statistica} \times \text{Potenza} \times \text{Moltiplicatore del tratto}
```

La statistica usata è **Medicina** per il recupero della Resistenza e **Coordinamento** per il recupero delle Risorse.

## 8. Esperienza e progressione

Quando una chiamata viene risolta, l'esperienza della chiamata, cioè la somma dell'esperienza di tutti i suoi pericoli, viene suddivisa in parti uguali tra le unità ancora attive che hanno partecipato all'intervento. Le unità esauste non ricevono esperienza.

Ogni parte viene moltiplicata per il moltiplicatore di esperienza del tratto: il tratto **Novellino** applica un moltiplicatore pari a **1,2**.

### 8.1 Soglie per il livello successivo

L'esperienza si accumula durante la notte e non si azzera quando l'unità sale di livello. Un'unità passa al livello successivo quando la sua **esperienza totale** raggiunge la soglia:

```math
\text{Esperienza totale richiesta} = 50 \times \text{livello corrente}
```

Le prime soglie sono quindi:

| Passaggio | Esperienza totale richiesta |
| --- | ---: |
| Livello 1 → 2 | 50 |
| Livello 2 → 3 | 100 |
| Livello 3 → 4 | 150 |
| Livello 4 → 5 | 200 |

Ad esempio, un'unità con 120 punti di esperienza è al livello 3 e raggiungerà il livello 4 a 150 punti.

Il sistema gestisce anche salite di livello multiple quando l'esperienza accumulata supera più soglie in una volta.

### 8.2 Effetti del passaggio di livello

Quando un'unità sale di livello:

- aumentano le statistiche secondo la crescita prevista dal tipo di mezzo;
- vengono ripristinate al massimo Resistenza e Risorse;
- al livello 3 si sbloccano le manovre avanzate previste per il mezzo.

L'Elisoccorso fa eccezione: sale di livello, ma le sue statistiche non crescono e non ha manovre avanzate.

## 9. Condizioni di vittoria e sconfitta

La partita si conclude con una **sconfitta** se l'Indice di Crisi raggiunge **100**, in qualunque momento della notte.

Per ottenere la **vittoria** è necessario:

1. raggiungere la fase finale delle 06:00;
2. risolvere tutte le chiamate previste nella fase finale;
3. mantenere l'Indice di Crisi sotto 100.

Al termine viene prodotto il rapporto della notte, che riepiloga le chiamate risolte, fallite e ignorate, l'Indice di Crisi finale e le tre unità con più chiamate risolte.
