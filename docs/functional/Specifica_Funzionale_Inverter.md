# Specifica funzionale dell'inverter

| Informazione | Descrizione |
|---|---|
| Progetto | Simulatore di motore asincrono |
| Componente | Inverter ideale V/f |
| Versione | 1.1 |
| Data prima versione | 15/12/2026 |
| Stato | Specifica funzionale approvata – Implementazione da avviare |

---

## 1. Obiettivo del componente

L'inverter dovrà simulare il comportamento funzionale di un convertitore di frequenza ideale operante mediante controllo scalare tensione/frequenza (V/f).

Il componente dovrà generare i valori di tensione e frequenza necessari ad alimentare il modello matematico di un motore asincrono trifase.

L'inverter dovrà operare indipendentemente dalle caratteristiche del motore e non dovrà ricevere alcuna retroazione da quest'ultimo.

## 2. Perimetro funzionale

### 2.1 Funzionalità incluse

- Controllo scalare V/f.
- Rampe lineari di accelerazione.
- Rampe lineari di decelerazione.
- Generazione di frequenze positive e negative.
- Inversione del senso di rotazione mediante attraversamento dello zero.
- Comando di abilitazione e disabilitazione.
- Arresto controllato mediante rampa di decelerazione.
- Limitazione della tensione massima di uscita.
- Validazione del riferimento di frequenza.
- Validazione dei parametri di configurazione.
- Restituzione dello stato operativo.
- Elaborazione mediante intervallo temporale configurabile, fornito dal simulatore.

### 2.2 Funzionalità escluse

- Controllo vettoriale.
- Compensazione dello scorrimento.
- Voltage boost.
- Rampe con profilo a S.
- Modulazione PWM.
- Simulazione dell'elettronica di potenza.
- Tensione di alimentazione a monte dell'inverter.
- Perdite elettriche.
- Limitazione della corrente.
- Protezioni elettriche e allarmi dell'inverter.
- Frenatura mediante iniezione di corrente continua.
- Arresto per inerzia.
- Retroazione dal motore.

## 3. Indipendenza funzionale

L'inverter dovrà essere implementato come modello matematico indipendente.

Il modello non dovrà presentare dipendenze da:

- WPF.
- Componenti dell'interfaccia grafica.
- Timer di sistema.
- Protocolli di comunicazione hardware.
- Parametri caratteristici del motore.

Il motore di simulazione dovrà fornire all'inverter l'intervallo temporale da elaborare a ogni iterazione.

L'inverter non dovrà gestire autonomamente la temporizzazione della propria esecuzione.

## 4. Classificazione dei dati

I dati dell'inverter dovranno essere suddivisi in tre categorie.

| Categoria | Descrizione | Accessibilità |
|---|---|---|
| Configuration | Parametri di configurazione del componente | Lettura e scrittura a simulazione ferma |
| Commands | Comandi operativi e riferimenti | Lettura e scrittura anche durante la simulazione |
| Feedback | Valori calcolati e informazioni operative | Sola lettura |

## 5. Parametri di configurazione

| Parametro | Simbolo | Unità | Valore di esempio |
|---|---|---|---:|
| Base Voltage | Vbase | V concatenati RMS | 400 |
| Base Frequency | Fbase | Hz | 50 |
| Maximum Voltage | Vmax | V concatenati RMS | 400 |
| Maximum Frequency | Fmax | Hz | 70 |
| Ramp Base Frequency | Framp | Hz | 50 |
| Acceleration Time | Tacc | s | 5 |
| Deceleration Time | Tdec | s | 10 |

I valori riportati nella tabella sono puramente esemplificativi e non costituiscono valori predefiniti obbligatori.

### 5.1 Descrizione dei parametri

**Base Voltage**

Tensione concatenata RMS della fondamentale alla frequenza base, utilizzata per determinare il coefficiente della caratteristica V/f.

**Base Frequency**

Frequenza utilizzata, insieme alla tensione base, per determinare il coefficiente della caratteristica V/f.

**Maximum Voltage**

Valore massimo configurabile per la tensione concatenata RMS della fondamentale in uscita.

**Maximum Frequency**

Valore massimo assoluto ammissibile per il riferimento di frequenza.

**Ramp Base Frequency**

Frequenza di riferimento utilizzata per determinare le pendenze delle rampe di accelerazione e decelerazione.

**Acceleration Time**

Tempo necessario per incrementare il modulo della frequenza di una quantità pari alla Ramp Base Frequency.

**Deceleration Time**

Tempo necessario per decrementare il modulo della frequenza di una quantità pari alla Ramp Base Frequency.

### 5.2 Vincoli di configurazione

I parametri di configurazione dovranno essere modificabili esclusivamente a simulazione ferma.

Tutti i parametri numerici dovranno assumere valori finiti.

Dovranno essere rispettate le seguenti condizioni:

```text
Vbase > 0
Fbase > 0
Vmax  > 0
Fmax  > 0
Framp > 0

Tacc >= 0
Tdec >= 0
```

Dovranno inoltre essere rispettati i seguenti vincoli di coerenza:

```text
Vbase <= Vmax
Fbase <= Fmax
Framp <= Fmax
```

La Ramp Base Frequency dovrà essere indipendente dalla Base Frequency e dalla Maximum Frequency, nel rispetto dei vincoli precedentemente definiti.

### 5.3 Gestione delle configurazioni non valide

Qualora l'utente confermi un valore di configurazione non valido:

1. La modifica dovrà essere rifiutata.
2. Il precedente valore valido dovrà essere conservato e ripristinato nell'interfaccia.
3. L'applicazione dovrà visualizzare un popup contenente la motivazione del rifiuto.
4. Gli altri parametri di configurazione dovranno rimanere invariati.

La validazione dovrà essere eseguita alla conferma della modifica, non durante la digitazione dei singoli caratteri.

La validità della configurazione dovrà essere garantita dal modello indipendentemente dall'interfaccia grafica.

La visualizzazione dei popup sarà invece responsabilità dell'applicazione.

## 6. Comandi operativi

| Comando | Tipo funzionale | Unità |
|---|---|---|
| Enable | Booleano | — |
| Frequency Reference | Numerico con segno | Hz |

### 6.1 Enable

Quando Enable assume valore True, l'inverter dovrà utilizzare il riferimento di frequenza memorizzato come riferimento effettivo.

Quando Enable assume valore False, il riferimento effettivo dovrà essere pari a zero.

La disabilitazione dell'inverter non dovrà cancellare o modificare il riferimento di frequenza memorizzato.

La frequenza di uscita dovrà evolvere verso zero mediante la rampa di decelerazione prevista.

### 6.2 Frequency Reference

Il riferimento di frequenza dovrà essere rappresentato mediante un valore numerico finito con segno.

Il valore dovrà rispettare il seguente intervallo:

```text
-Fmax <= FrequencyReference <= Fmax
```

Il significato del segno sarà il seguente:

| Valore | Significato |
|---|---|
| Positivo | Senso di rotazione diretto del campo magnetico |
| Negativo | Senso di rotazione inverso del campo magnetico |
| Nullo | Frequenza di uscita richiesta pari a zero |

Il segno della frequenza rappresenta la direzione comandata del campo magnetico rotante e non necessariamente il senso di rotazione meccanico effettivo del motore.

### 6.3 Gestione dei comandi non validi

Qualora l'utente confermi un riferimento di frequenza non valido:

- Il nuovo valore dovrà essere rifiutato.
- Il precedente riferimento valido dovrà essere conservato e ripristinato nell'interfaccia.
- L'applicazione dovrà visualizzare un popup di avvertimento.
- La simulazione dovrà proseguire senza interruzioni.

### 6.4 Modifica della frequenza massima

Qualora una modifica valida della Maximum Frequency renda il riferimento di frequenza memorizzato non più ammissibile, quest'ultimo dovrà essere automaticamente limitato.

```text
FrequencyReference =
    max(-Fmax, min(FrequencyReference, Fmax))
```

Esempio:

```text
Maximum Frequency precedente = 70 Hz
Frequency Reference          = -60 Hz

Nuova Maximum Frequency      = 50 Hz

Nuovo Frequency Reference    = -50 Hz
```

L'applicazione dovrà visualizzare un popup per informare l'utente dell'avvenuta modifica automatica.

Il popup non dovrà essere visualizzato qualora il riferimento rimanga invariato.

Questo comportamento costituisce un'eccezione esplicita al principio generale secondo cui la modifica di un parametro non deve comportare modifiche implicite ad altri valori.

## 7. Riferimento effettivo di frequenza

Il riferimento effettivo dovrà essere determinato secondo la seguente logica:

```text
Se Enable = True:
    EffectiveReference = FrequencyReference

Altrimenti:
    EffectiveReference = 0
```

Il riferimento effettivo dovrà essere ricalcolato a ogni iterazione della simulazione.

## 8. Generazione delle rampe

### 8.1 Caratteristiche delle rampe

L'inverter dovrà utilizzare rampe di frequenza lineari.

Le pendenze di accelerazione e decelerazione dovranno essere indipendenti.

Per tempi di rampa maggiori di zero:

```text
AccelerationRate = Framp / Tacc

DecelerationRate = Framp / Tdec
```

Entrambe le pendenze saranno espresse in Hz/s.

Le pendenze dovranno essere calcolate a partire dai parametri di configurazione e non dovranno costituire parametri configurabili indipendenti.

### 8.2 Tempi di rampa nulli

Un tempo di rampa pari a zero dovrà essere considerato valido.

```text
Tacc = 0 → Accelerazione istantanea

Tdec = 0 → Decelerazione istantanea
```

Il modello matematico dovrà gestire esplicitamente tali condizioni, evitando qualsiasi divisione per zero.

### 8.3 Selezione della rampa

La selezione della rampa dovrà dipendere dalla frequenza di uscita attuale, dal riferimento effettivo e dai rispettivi segni.

| Frequenza attuale | Riferimento effettivo | Comportamento |
|---:|---:|---|
| +20 Hz | +50 Hz | Accelerazione |
| +50 Hz | +20 Hz | Decelerazione |
| −20 Hz | −50 Hz | Accelerazione |
| −50 Hz | −20 Hz | Decelerazione |
| +50 Hz | 0 Hz | Decelerazione |
| −50 Hz | 0 Hz | Decelerazione |
| 0 Hz | +50 Hz | Accelerazione |
| 0 Hz | −50 Hz | Accelerazione |
| +50 Hz | −50 Hz | Decelerazione seguita da accelerazione |
| −50 Hz | +50 Hz | Decelerazione seguita da accelerazione |

Il concetto di accelerazione e decelerazione è riferito al modulo della frequenza e non al semplice incremento o decremento del suo valore algebrico.

### 8.4 Modifica del riferimento durante una rampa

Una modifica del Frequency Reference o del comando Enable dovrà influenzare il riferimento effettivo utilizzato dalla successiva iterazione della simulazione.

La nuova evoluzione dovrà partire sempre dalla frequenza di uscita attuale.

Non dovrà essere necessario completare una rampa precedentemente avviata prima di elaborare il nuovo riferimento.

Il modello non dovrà richiedere la memorizzazione di una traiettoria completa.

### 8.5 Inversione del senso di rotazione

Quando la frequenza di uscita e il riferimento effettivo presentano segni opposti:

1. La frequenza di uscita dovrà decelerare verso zero.
2. La frequenza zero dovrà essere raggiunta esattamente.
3. La frequenza di uscita dovrà accelerare verso il riferimento effettivo nella direzione opposta.

Le pendenze di accelerazione e decelerazione dovranno essere applicate indipendentemente.

### 8.6 Utilizzo del tempo residuo

Qualora la frequenza zero venga raggiunta prima del termine dell'intervallo temporale corrente, il tempo residuo dovrà essere utilizzato per accelerare nella direzione opposta.

Esempio:

```text
Frequenza attuale:          +0,2 Hz
Riferimento effettivo:      -50 Hz
Pendenza decelerazione:       5 Hz/s
Pendenza accelerazione:     10 Hz/s
Intervallo di simulazione:  0,1 s

Tempo necessario per raggiungere zero:
0,2 / 5 = 0,04 s

Tempo residuo:
0,1 - 0,04 = 0,06 s

Frequenza finale:
-10 * 0,06 = -0,6 Hz
```

Il modello non dovrà introdurre ritardi artificiali durante l'attraversamento dello zero.

### 8.7 Raggiungimento esatto del riferimento

Quando il tempo disponibile nell'iterazione è sufficiente per raggiungere il riferimento effettivo, la frequenza di uscita dovrà essere assegnata direttamente al valore del riferimento.

La frequenza di uscita non dovrà oltrepassare il riferimento.

Lo stesso principio dovrà essere applicato al raggiungimento dello zero durante un'inversione.

Il modello non dovrà affidarsi esclusivamente alla somma ripetuta di incrementi numerici per raggiungere il riferimento.

Eventuali accorgimenti interni relativi alla rappresentazione dei numeri in virgola mobile potranno essere introdotti durante lo sviluppo, senza alterare il comportamento funzionale definito.

## 9. Generazione della tensione

L'inverter dovrà calcolare la tensione di uscita a partire dalla frequenza di uscita attuale.

Il coefficiente della caratteristica V/f dovrà essere determinato come segue:

```text
VfRatio = Vbase / Fbase
```

La tensione di uscita dovrà essere calcolata mediante la seguente relazione:

```text
OutputVoltage =
    min(VfRatio * abs(OutputFrequency), Vmax)
```

La tensione di uscita dovrà:

- Essere sempre non negativa.
- Rappresentare la tensione concatenata RMS della fondamentale ai morsetti di uscita.
- Essere pari a zero quando la frequenza di uscita è nulla.
- Non superare la tensione massima configurata.

### 9.1 Esempio di caratteristica V/f

Configurazione:

```text
Vbase = 400 V
Fbase = 50 Hz
Vmax  = 400 V
Fmax  = 70 Hz
```

Il coefficiente V/f risultante sarà pari a 8 V/Hz.

| Frequenza di uscita | Tensione di uscita |
|---:|---:|
| −70 Hz | 400 V |
| −50 Hz | 400 V |
| −25 Hz | 200 V |
| 0 Hz | 0 V |
| +25 Hz | 200 V |
| +50 Hz | 400 V |
| +70 Hz | 400 V |

L'inverter non dovrà effettuare calcoli relativi al flusso magnetico, alla coppia, allo scorrimento o alla velocità meccanica del motore.

Tali grandezze saranno responsabilità del modello matematico del motore.

La caratteristica V/f e il limite Vmax definiscono la tensione di uscita. Il modello non richiede una tensione di alimentazione a monte. Il [motore](Specifica_Funzionale_Motore.md) usa un circuito equivalente a stella e ricava la tensione per fase dividendo Output Voltage per √3.

## 10. Feedback

| Feedback | Tipo funzionale | Unità |
|---|---|---|
| Output Frequency | Numerico con segno | Hz |
| Output Voltage | Numerico non negativo | V concatenati RMS della fondamentale |
| Operating State | Enumerativo | — |

Tutti i feedback dovranno essere accessibili in sola lettura da parte dell'utente.

## 11. Stati operativi

Dovranno essere previsti quattro stati operativi.

| Stato | Descrizione |
|---|---|
| Stopped | Inverter disabilitato e frequenza di uscita nulla |
| Steady | Inverter abilitato e riferimento effettivo raggiunto |
| Accelerating | Frequenza in evoluzione verso un riferimento di modulo maggiore nella stessa direzione, oppure partenza da zero |
| Decelerating | Frequenza in evoluzione verso un riferimento di modulo minore, verso zero oppure verso un riferimento di segno opposto |

Lo stato operativo dovrà essere derivato dalle condizioni matematiche presenti al termine di ogni iterazione della simulazione.

Lo stato operativo non dovrà governare il calcolo delle rampe.

Il modello non dovrà richiedere una macchina a stati operativi per generare la frequenza di uscita.

### 11.1 Condizioni particolari

| Condizione | Stato risultante |
|---|---|
| Inverter abilitato con riferimento e uscita pari a zero | Steady |
| Inverter disabilitato con frequenza di uscita non nulla | Decelerating |
| Inverter disabilitato con frequenza di uscita nulla | Stopped |
| Inversione del senso di rotazione | Decelerating seguito da Accelerating |
| Raggiungimento del riferimento con inverter abilitato | Steady |

In presenza di tempi di rampa nulli, gli stati intermedi potrebbero non essere osservabili.

Questo comportamento è coerente con la natura ideale del modello.

## 12. Inizializzazione

### 12.1 Prima inizializzazione

| Variabile | Valore iniziale |
|---|---|
| Configuration | Configurazione predefinita |
| Enable | False |
| Frequency Reference | 0 Hz |
| Effective Reference | 0 Hz |
| Output Frequency | 0 Hz |
| Output Voltage | 0 V |
| Operating State | Stopped |

I valori predefiniti dei parametri di configurazione dovranno essere definiti successivamente.

### 12.2 Avvio di una nuova simulazione

All'avvio di una nuova simulazione dovrà essere applicato il seguente comportamento:

| Variabile | Comportamento |
|---|---|
| Configuration | Conservata |
| Enable | Reimpostato a False |
| Frequency Reference | Conservato |
| Effective Reference | Reimpostato a zero |
| Output Frequency | Reimpostato a zero |
| Output Voltage | Reimpostato a zero |
| Operating State | Reimpostato a Stopped |

L'utente dovrà abilitare esplicitamente l'inverter per avviare la generazione della frequenza.

La persistenza dei dati tra differenti sessioni dell'applicazione non è attualmente definita.

La pausa congela lo stato dell'inverter e il tempo simulato. La ripresa prosegue dallo stesso stato. La disabilitazione dell'inverter durante una prova continua ad applicare la rampa di decelerazione secondo il comando Enable.

## 13. Intervallo temporale di simulazione

L'intervallo temporale di simulazione dovrà appartenere alla configurazione generale del simulatore e non alla configurazione specifica dell'inverter.

Il parametro dovrà essere modificabile esclusivamente a simulazione ferma.

L'inverter dovrà ricevere l'intervallo temporale da elaborare a ogni iterazione.

L'intervallo temporale di simulazione dovrà essere indipendente dalla frequenza di aggiornamento dell'interfaccia grafica.

A livello di configurazione, il parametro sarà espresso in millisecondi e dovrà essere convertito nelle unità di misura coerenti con il modello matematico.

Esempio:

```text
Simulation Time Step = 100 ms

Intervallo utilizzato nei calcoli = 0,1 s
```

Il valore predefinito è 20 ms. Il parametro accetta valori finiti nell'intervallo da 1 a 100 ms, estremi inclusi.

Il passo generale delimita l'intervallo elaborato dall'inverter e dal motore e determina gli istanti di pubblicazione dei feedback di fine passo. L'integrazione interna del motore e il campionamento delle forme d'onda seguono i rispettivi intervalli definiti nella [specifica del motore](Specifica_Funzionale_Motore.md).

## 14. Sequenza logica di elaborazione

A ogni iterazione della simulazione dovranno essere eseguite le seguenti operazioni logiche:

```text
1. Acquisizione dei comandi operativi.

2. Calcolo del riferimento effettivo di frequenza.

3. Individuazione della rampa applicabile.

4. Calcolo dell'evoluzione della frequenza di uscita.

5. Elaborazione dell'eventuale tempo residuo
   dopo l'attraversamento dello zero.

6. Assegnazione esatta del riferimento
   qualora venga raggiunto.

7. Calcolo della tensione di uscita.

8. Determinazione dello stato operativo.

9. Pubblicazione dei feedback.
```

Il calcolo dovrà utilizzare l'intervallo temporale fornito dal simulatore e la frequenza di uscita risultante dalla precedente iterazione.

Il motore deve poter usare l'andamento della frequenza e della tensione all'interno del passo, comprese le variazioni di pendenza, le transizioni istantanee, l'attraversamento dello zero e il raggiungimento del riferimento. La tensione in ciascun istante segue la caratteristica V/f della sezione 9 applicata alla frequenza di quell'istante. I feedback dell'inverter rappresentano la fine del passo.

L'elaborazione matematica non dovrà richiedere operazioni di comunicazione hardware o interazioni con l'interfaccia grafica.

La sequenza descritta rappresenta il comportamento logico richiesto e non impone una specifica struttura dei metodi C#.

## 15. Verifica funzionale

### 15.1 Configurazione di riferimento per i test

```text
Base Voltage:          400 V
Base Frequency:        50 Hz
Maximum Voltage:       400 V
Maximum Frequency:     70 Hz
Ramp Base Frequency:   50 Hz
Acceleration Time:      5 s
Deceleration Time:     10 s

Acceleration Rate:     10 Hz/s
Deceleration Rate:      5 Hz/s
```

I singoli casi di test potranno prevedere modifiche alla configurazione di riferimento, qualora necessarie alla verifica di specifiche condizioni.

### 15.2 Test del modello matematico

| ID | Descrizione | Risultato atteso |
|---|---|---|
| T001 | Accelerazione da 0 a +50 Hz | 5 s |
| T002 | Accelerazione da 0 a −50 Hz | 5 s |
| T003 | Decelerazione da +50 a 0 Hz | 10 s |
| T004 | Decelerazione da −50 a 0 Hz | 10 s |
| T005 | Inversione da +50 a −50 Hz | 15 s |
| T006 | Inversione da −50 a +50 Hz | 15 s |
| T007 | Accelerazione da +20 a +40 Hz | 2 s |
| T008 | Decelerazione da +40 a +20 Hz | 4 s |
| T009 | Frequenza di uscita +25 Hz | Tensione di uscita 200 V |
| T010 | Frequenza di uscita −25 Hz | Tensione di uscita 200 V |
| T011 | Frequenza di uscita +70 Hz | Tensione di uscita 400 V |
| T012 | Frequenza di uscita 0 Hz | Tensione di uscita 0 V |
| T013 | Accelerazione da 0 a +50 Hz con Tacc = 0 | Istantanea |
| T014 | Decelerazione da +50 a 0 Hz con Tdec = 0 | Istantanea |
| T015 | Inversione da +0,2 Hz verso −50 Hz con intervallo di 100 ms | Frequenza finale −0,6 Hz |
| T016 | Evoluzione da 49,8 Hz verso 50 Hz con intervallo di 100 ms | Frequenza finale esattamente pari a 50 Hz |

### 15.3 Test operativi e applicativi

| ID | Descrizione | Risultato atteso |
|---|---|---|
| T017 | Disabilitazione durante l'accelerazione | Decelerazione dalla frequenza attuale |
| T018 | Riabilitazione durante la decelerazione | Evoluzione verso il riferimento memorizzato |
| T019 | Modifica del riferimento durante una rampa | Nuova evoluzione dalla frequenza attuale |
| T020 | Inserimento di una configurazione non valida | Rifiuto, ripristino del valore e popup |
| T021 | Inserimento di un riferimento fuori limite | Rifiuto, ripristino del valore e popup |
| T022 | Riduzione della frequenza massima sotto il modulo del riferimento memorizzato | Limitazione del riferimento e popup |
| T023 | Avvio di una nuova simulazione | Configurazione e riferimento conservati; inverter disabilitato e uscite nulle |
| T024 | Tentativo di modifica della configurazione durante la simulazione | Modifica impedita |
| T025 | Verifica degli stati operativi | Stato coerente con le condizioni matematiche |
| T026 | Inizializzazione della durata del passo generale | Valore predefinito pari a 20 ms |
| T027 | Impostazione della durata del passo a simulazione ferma | 1 ms e 100 ms accettati. Valori inferiori a 1 ms o superiori a 100 ms rifiutati |
| T028 | Vbase = 400 V e Fbase = 50 Hz, uscita a 50 Hz e Vmax = 400 V | 400 V concatenati RMS in uscita, pari a circa 230,94 V per fase nell'equivalente a stella del motore |
| T029 | Pausa e ripresa durante una rampa | Stato dell'inverter e tempo conservati in pausa. La rampa riprende dalla frequenza raggiunta |
| T030 | Rampa all'interno del passo da 20 a 21 Hz con caratteristica di esempio a 8 V/Hz | Andamento disponibile al motore da 20 a 21 Hz e da 160 a 168 V. Feedback finali di 21 Hz e 168 V |

### 15.4 Indipendenza dei test

I test del modello matematico dovranno essere eseguibili indipendentemente da WPF e dai timer di sistema.

I test applicativi dovranno verificare:

- Interazione con l'interfaccia grafica.
- Visualizzazione dei popup.
- Ripristino dei valori precedenti.
- Blocco dei parametri di configurazione.
- Gestione dei comandi operativi.
- Visualizzazione dei feedback.

Il presente elenco costituisce una prima definizione dei casi di test funzionali.

Durante la progettazione tecnica e l'implementazione dovranno essere aggiunti ulteriori casi di test relativi alle condizioni limite.

## 16. Registro delle decisioni approvate

| ID | Decisione approvata |
|---|---|
| D001 | Applicazione desktop sviluppata in C# e WPF |
| D002 | Simulazione dinamica di un motore asincrono |
| D003 | Inverter ideale con controllo scalare V/f |
| D004 | Configurazione modificabile a simulazione ferma |
| D005 | Comandi operativi modificabili durante la simulazione |
| D008 | Caratteristica V/f lineare con limitazione della tensione |
| D009 | Rampe lineari di accelerazione e decelerazione indipendenti |
| D010 | Frequenza base delle rampe indipendente |
| D011 | Riferimento di frequenza con segno |
| D012 | Inversione del senso di rotazione mediante attraversamento dello zero |
| D013 | Comando Enable e arresto mediante rampa |
| D014 | Conservazione del riferimento con inverter disabilitato |
| D015 | Conservazione della configurazione e del riferimento tra simulazioni |
| D016 | Validazione individuale dei parametri di configurazione |
| D017 | Ammissibilità dei tempi di rampa nulli |
| D018 | Vincoli di coerenza tra parametri di configurazione |
| D019 | Rifiuto delle modifiche di configurazione non valide |
| D020 | Visualizzazione di un popup per configurazioni non valide |
| D021 | Ripristino del precedente valore valido |
| D022 | Rifiuto dei riferimenti di frequenza non validi con popup |
| D023 | Limitazione automatica del riferimento dopo una riduzione valida della frequenza massima |
| D024 | Ricalcolo dinamico della rampa a partire dalla frequenza attuale |
| D025 | Elaborazione del tempo residuo dopo l'attraversamento dello zero |
| D026 | Intervallo temporale di simulazione configurabile |
| D027 | Intervallo temporale fornito dal motore di simulazione |
| D028 | Definizione di quattro stati operativi |
| D029 | Stati operativi derivati dalle condizioni matematiche |
| D030 | Assegnazione esatta del riferimento e dello zero |
| D031 | Definizione dei casi di test funzionali prima dell'implementazione |
| D032 | Modello matematico indipendente da WPF |
| D033 | Modello matematico indipendente dai timer di sistema |
| D034 | Separazione tra test matematici e test applicativi |
| D050 | Andamento di tensione e frequenza disponibile al motore durante il passo |
| D053 | Output Voltage, Vbase e Vmax espressi come tensioni concatenate RMS della fondamentale |
| D055 | Alimentazione a monte fuori perimetro. Uscita determinata dalla caratteristica V/f e da Vmax |
| D061 | Passo generale predefinito di 20 ms |
| D062 | Passo generale compreso tra 1 e 100 ms, estremi inclusi |
| D063 | Avvio di una nuova prova con inverter disabilitato. Pausa e ripresa con conservazione dello stato |

## 17. Decisioni aperte e aspetti implementativi

I seguenti argomenti non sono ancora stati definiti o approvati definitivamente.

| Argomento | Stato |
|---|---|
| D006 - Gestione degli stati generali del simulatore | Definito il comportamento di nuova prova, pausa e ripresa (D063). Restano aperte le altre transizioni generali |
| D007 – Separazione formale dei comandi del simulatore da quelli dell'inverter | Da approvare |
| Valori predefiniti della configurazione | Da definire |
| Tipi di dato C# | Da definire |
| Gestione della precisione numerica | Da definire |
| Architettura software | Da definire |
| Struttura della soluzione e dei progetti C# | Da definire |
| Threading e concorrenza | Da definire |
| Layout grafico WPF | Da definire |
| Implementazione dei popup | Da definire |
| Persistenza della configurazione | Da definire |
| Catalogo completo dei test delle condizioni limite | Da completare |

Tali argomenti dovranno essere affrontati durante le successive fasi di definizione del progetto e di progettazione tecnica.

Non dovranno essere considerati requisiti già approvati.

## 18. Criteri di accettazione

Il componente inverter potrà essere considerato funzionalmente conforme quando:

- Tutti i requisiti funzionali approvati saranno implementati.
- Tutti i casi di test applicabili saranno superati.
- I vincoli di configurazione e dei comandi saranno rispettati.
- Le uscite di tensione e frequenza rispetteranno il comportamento matematico definito.
- L'andamento interno di frequenza e tensione sarà disponibile al modello del motore nello stesso intervallo del simulatore.
- L'inversione del senso di rotazione elaborerà correttamente il tempo residuo.
- Il modello matematico sarà eseguibile indipendentemente da WPF e dai timer di sistema.
- Il comportamento applicativo sarà conforme ai requisiti di validazione e interazione approvati.

---

**Fine della specifica funzionale - Versione 1.1**
