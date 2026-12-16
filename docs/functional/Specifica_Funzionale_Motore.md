# Specifica funzionale del motore asincrono

| Informazione | Descrizione |
|---|---|
| Progetto | Simulatore Motore Asincrono - C# |
| Componente | Motore asincrono trifase a vuoto |
| Versione | 1.1 |
| Stato | Decisioni funzionali approvate D035–D066. Verifiche da completare durante l’implementazione nella sezione 12 |

## 1. Obiettivo e perimetro

Il motore riceve frequenza e tensione dall’inverter e calcola l’evoluzione della velocità del rotore, la coppia elettromagnetica e le correnti statoriche. Il modello usa un circuito equivalente per fase in regime quasi stazionario, accoppiato alla dinamica meccanica del rotore.

Il carico meccanico esterno è pari a zero. Il rotore ha inerzia e perdite meccaniche interne. Le forme d’onda statoriche rappresentano la fondamentale sinusoidale di alimentazione trifase bilanciata. L’accoppiamento è unidirezionale dall’[inverter](Specifica_Funzionale_Inverter.md) al motore.

## 2. Dati di targa

Tutti i campi sono obbligatori. I dati di targa, i parametri del circuito equivalente e l’inerzia \(J\) si modificano solo a simulazione ferma. Sono in sola lettura durante l’esecuzione e in pausa.

| Dato | Unità o formato | Utilizzo |
|---|---|---|
| Tensione nominale concatenata | V RMS | Impedenza base e verifica di potenza |
| Corrente nominale di linea | A RMS | Impedenza base e verifica di potenza |
| Frequenza nominale | Hz | Induttanza base e velocità sincrona nominale |
| Numero totale di poli | Intero positivo pari | Velocità sincrona e selezione dell’inerzia |
| Collegamento degli avvolgimenti | Stella (Y) o triangolo (Δ) | Identificazione del punto di targa selezionato e relazione tra correnti di linea e di avvolgimento |
| Velocità nominale | RPM | Scorrimento nominale, verifica della targa e stima di \(B\) |
| Potenza nominale all’albero | kW | Scelta dell’inerzia, stima di \(B\) e verifica di potenza |
| Fattore di potenza nominale | \(\cos\varphi_n\), adimensionale | Verifica di potenza |
| Rendimento nominale | % | Stima di \(B\) e verifica di potenza |

L’utente seleziona il collegamento effettivo e inserisce direttamente tensione e corrente nominali corrispondenti. Per una targa con 230 V Δ e 400 V Y si immette 230 V se il collegamento è Δ, oppure 400 V se è Y, insieme alla corrente di linea della stessa riga di targa.

## 3. Validazione dei dati di targa

Un dato mancante o invalido blocca l’applicazione della configurazione e identifica il campo da correggere.

| Campo o relazione | Condizione |
|---|---|
| Numeri | Tutti finiti |
| Tensione, corrente, frequenza, potenza all’albero e velocità nominali | Tutti strettamente positivi |
| Numero totale di poli \(p\) | Intero positivo pari |
| Collegamento | Y oppure Δ |
| Fattore di potenza | \(0 < \cos\varphi_n \leq 1\) |
| Rendimento | \(0\% < \eta_n < 100\%\) |
| Velocità nominale \(n_n\) | Inferiore a \(n_{\mathrm{sin},n}=120 f_n/p\) |

Il controllo di coerenza della potenza usa il rendimento \(\eta_n\) espresso come frazione.

\[
P_{\mathrm{stima,kW}}
=\frac{\sqrt{3}\,V_n I_n\cos\varphi_n\,\eta_n}{1000}
\qquad
\delta_P[\%]
=100\,\frac{|P_{\mathrm{stima,kW}}-P_{\mathrm{n,kW}}|}{P_{\mathrm{n,kW}}}
\]

Se \(\delta_P > 10\%\), l’utente riceve un avviso con la potenza dichiarata, la potenza calcolata e lo scostamento percentuale. L’avviso consente di applicare la configurazione. Il 10% esatto rientra nell’intervallo senza avviso.

## 4. Circuito equivalente e parametri suggeriti

Il circuito equivalente è un modello a T per fase, riferito allo statore, con i parametri riportati nella tabella. I coefficienti adimensionali del profilo derivano dai risultati pubblicati per un motore di riferimento da 1,5 kW, 400 V, 3,45 A a stella e 50 Hz. La ripartizione delle induttanze di dispersione del profilo è 50/50.

| Parametro | Simbolo | Unità | Coefficiente approvato |
|---|---|---:|---:|
| Resistenza statorica | \(R_1\) | Ω | 0,0687 |
| Resistenza rotorica riferita allo statore | \(R'_2\) | Ω | 0,0650 |
| Induttanza di dispersione statorica | \(L_{\sigma1}\) | mH | 0,0810 |
| Induttanza di dispersione rotorica riferita allo statore | \(L'_{\sigma2}\) | mH | 0,0810 |
| Induttanza magnetizzante | \(L_m\) | mH | 1,5065 |

Per scalare il profilo usiamo la rappresentazione trifase equivalente a stella con la tensione concatenata e la corrente di linea immesse dall’utente.

\[
Z_{\mathrm{base}}=\frac{V_n}{\sqrt{3}I_n}
\qquad
L_{\mathrm{base}}=\frac{Z_{\mathrm{base}}}{2\pi f_n}
\]

Ogni resistenza suggerita è il suo coefficiente moltiplicato per \(Z_{\mathrm{base}}\). Ogni induttanza suggerita è il suo coefficiente moltiplicato per \(L_{\mathrm{base}}\). Il risultato dell’induttanza in henry si moltiplica per 1000 per visualizzarlo in millihenry. Le basi si conservano a piena precisione per i calcoli e gli arrotondamenti si applicano alla visualizzazione.

Per esempio, per 400 V, 3,4 A e 50 Hz, le stime sono \(R_1\approx4{,}666\ \Omega\), \(R'_2\approx4{,}415\ \Omega\), \(L_{\sigma1}=L'_{\sigma2}\approx17{,}513\ \mathrm{mH}\) e \(L_m\approx325{,}716\ \mathrm{mH}\).

La configurazione del circuito appartiene a una categoria distinta dalla targa. Ogni campo mostra il valore suggerito e può usare un valore automatico o manuale. Un cambio targa aggiorna tutti i suggerimenti e i valori effettivi dei campi automatici. I campi manuali conservano il valore scelto dall’utente. Il profilo fornisce stime iniziali, con accuratezza dipendente dalla somiglianza tra motore configurato e motore di riferimento.

Le due resistenze, le tre induttanze e l’inerzia \(J\) devono essere finite e strettamente positive. Un valore non valido blocca la modifica, identifica il campo da correggere e conserva l’ultima configurazione valida.

## 5. Calcolo elettrico

Per ogni istante di calcolo l’inverter fornisce la frequenza \(f\) con segno e la tensione concatenata RMS della fondamentale \(V\). Il circuito equivalente a stella usa la tensione per fase \(V_{\mathrm{fase,eq}}=V/\sqrt{3}\). Questa conversione si applica al circuito equivalente anche quando gli avvolgimenti fisici sono in triangolo. I parametri devono essere riferiti alla stessa rappresentazione equivalente.

Con \(p\) poli e \(n\) velocità effettiva del rotore con segno, si calcolano la velocità sincrona e, quando essa è diversa da zero, lo scorrimento.

\[
n_{\mathrm{sin}}=\frac{120f}{p}
\qquad
\omega_{\mathrm{sin}}=\frac{2\pi n_{\mathrm{sin}}}{60}
\qquad
s=\frac{n_{\mathrm{sin}}-n}{n_{\mathrm{sin}}}
\]

Le reattanze istantanee si calcolano con \(X=2\pi|f|L\), con le induttanze in henry. Il ramo statorico \(R_1+jX_{\sigma1}\) alimenta il parallelo del ramo magnetizzante \(jX_m\) e di quello rotorico \(R'_2/s+jX'_{\sigma2}\). La soluzione fornisce il fasore della corrente statorica dell’equivalente a stella, che corrisponde alla corrente di linea, e il fasore rotorico riferito allo statore \(I'_2\).

\[
P_{\mathrm{traferro}}=3|I'_2|^2\,\frac{R'_2}{s}
\qquad
T_{\mathrm{em}}=\frac{P_{\mathrm{traferro}}}{\omega_{\mathrm{sin}}}
\]

A scorrimento zero si usa il limite del ramo rotorico aperto e si ottiene coppia elettromagnetica zero. Il ramo magnetizzante può continuare ad assorbire corrente. La resistenza \(R'_2\) è un parametro costante della configurazione e il rapporto \(R'_2/s\) varia con lo scorrimento.

Con \(f=0\) l’inverter ideale fornisce anche \(V=0\). Il modello quasi stazionario ha quindi corrente e coppia elettromagnetica nulle, mentre il rotore evolve per effetto delle perdite meccaniche. In questo punto lo scorrimento è indefinito. Il calcolo gestisce le condizioni di zero senza produrre valori numerici indefiniti per corrente, coppia e velocità.

## 6. Inerzia e perdite meccaniche

| Parametro | Origine | Modificabilità |
|---|---|---|
| Inerzia del rotore \(J\), in kg·m² | Valore suggerito dal catalogo Siemens D 81.1, edizione 09/2023, serie SIMOTICS GP 1LE1002, dati a 50 Hz | L’utente può inserire il valore del proprio datasheet |
| Coefficiente delle perdite \(B\), in N·m·s/rad | Calcolato automaticamente dalla targa | Calcolo automatico a ogni modifica valida dei dati di targa |

Per stimare \(B\) si usa \(P_n\) in watt, \(\eta_n\) come frazione e \(n_n\) in RPM.

\[
\omega_n=\frac{2\pi n_n}{60}
\qquad
P_{\mathrm{perd,tot}}=P_n\left(\frac{1}{\eta_n}-1\right)
\qquad
B=\frac{0{,}10\,P_{\mathrm{perd,tot}}}{\omega_n^2}
\]

Il 10% è la quota fissa stimata per attrito e ventilazione. Con carico esterno pari a zero, la dinamica del rotore è:

\[
T_{\mathrm{perdite}}=B\omega
\qquad
J\frac{d\omega}{dt}=T_{\mathrm{em}}-B\omega
\qquad
n=\frac{60\omega}{2\pi}
\]

Il segno della coppia delle perdite segue quello della velocità nella sottrazione di bilancio. A regime a vuoto l’accelerazione è nulla quando \(T_{\mathrm{em}}=B\omega\). La coppia elettromagnetica sviluppata \(T_{\mathrm{em}}\) è una grandezza distinta dalla coppia nominale all’albero ricavabile dalla targa.

### 6.1 Tabella e selezione dell’inerzia

Ogni riga della tabella riporta potenza nominale, numero totale di poli, taglia IEC, codice del motore e inerzia \(J\) in kg·m². La ricerca usa potenza nominale all’albero e numero di poli. Per ogni ricerca si considerano esclusivamente le righe con lo stesso numero di poli.

| Disponibilità dei dati | Risultato |
|---|---|
| Corrispondenza esatta per potenza e poli | Valore \(J\) pubblicato in catalogo |
| Potenza tra due righe con gli stessi poli | Interpolazione lineare tra la potenza immediatamente inferiore e quella immediatamente superiore, identificata come stima |
| Potenza fuori intervallo o nessuna riga per quei poli | Inserimento manuale di \(J\) |

Per un motore da 0,15 kW e 4 poli, le due righe di riferimento sono 0,12 kW con \(J=0{,}00029\ \mathrm{kg\,m^2}\) e 0,18 kW con \(J=0{,}00037\ \mathrm{kg\,m^2}\). Il valore suggerito è \(0{,}00033\ \mathrm{kg\,m^2}\).

## 7. Elaborazione del passo e feedback

1. L’inverter determina l’andamento di frequenza e tensione nell’intervallo del simulatore, inclusi raggiungimento del riferimento, arresto e inversione se presenti.
2. Il motore integra la dinamica con Runge–Kutta del quarto ordine (RK4), con sottointervalli di al massimo 10 ms. Usa tensione e frequenza all’inizio, al punto medio e alla fine del sottointervallo. Esegue due valutazioni al punto medio con velocità stimate diverse e ricalcola la coppia per ogni valutazione. L’ultimo sottointervallo si accorcia se necessario per raggiungere la fine del passo.
3. I campioni delle correnti istantanee vengono calcolati alla cadenza definita nella sezione 8. Per un campione interno a un sottointervallo di integrazione, si interpola linearmente la velocità tra i due estremi del sottointervallo.
4. Alla fine del passo il modello pubblica RPM, coppia elettromagnetica e correnti RMS riferiti allo stesso istante. Per la coppia e le correnti finali usa la velocità raggiunta e i valori finali di tensione e frequenza. Lo scorrimento, dove definito, e la velocità sincrona sono grandezze calcolate del modello.

La durata del passo proviene dalla configurazione generale del simulatore. È modificabile a simulazione ferma da 1 a 100 ms, estremi inclusi, con valore predefinito di 20 ms. Per esempio, un passo da 25 ms è integrato con sottointervalli da 10, 10 e 5 ms. In un passo di 100 ms in cui la frequenza sale linearmente da 20 a 21 Hz, il calcolo del motore segue la rampa all’interno dell’intervallo e pubblica il risultato finale a 21 Hz.

### 7.1 Avvio, pausa e manovre dell’inverter

| Evento | Comportamento |
|---|---|
| Avvio di una nuova simulazione | Tempo simulato e angolo elettrico a zero, motore fermo e inverter disabilitato |
| Pausa | Il tempo simulato e lo stato del motore e dell’inverter restano congelati |
| Ripresa | La simulazione continua dal tempo e dallo stato raggiunti, con la stessa velocità e lo stesso angolo elettrico iniziali del punto di ripresa |
| Disabilitazione dell’inverter durante la prova | Il motore segue la rampa di discesa. A 0 Hz e 0 V può continuare a ruotare per inerzia e rallenta per le perdite interne |
| Riabilitazione dell’inverter durante la prova | Il motore riparte dagli RPM e dallo stato raggiunti mentre l’inverter segue il riferimento memorizzato |

## 8. Correnti RMS e forme d’onda

Il modello pubblica i valori RMS e le tre forme d’onda di linea e di avvolgimento con nomi distinti. Il modulo del fasore statorico dell’equivalente a stella è la corrente RMS quasi stazionaria di linea. In ciascuna terna bilanciata le tre fasi hanno lo stesso valore RMS. Ogni sinusoide ricostruita ha ampiezza di picco \(\sqrt{2}\,I_{\mathrm{RMS}}\). Il fasore fornisce lo sfasamento corrente–tensione e le tre fasi della stessa terna sono distanziate di \(120^\circ\).

| Collegamento effettivo | Relazione tra correnti di linea e di avvolgimento |
|---|---|
| Stella | Ogni corrente di linea coincide con quella dell’avvolgimento corrispondente |
| Triangolo | Con terne bilanciate, \(I_{\mathrm{avv,RMS}}=I_{\mathrm{linea,RMS}}/\sqrt{3}\). Le forme d’onda rispettano la relazione ai nodi del triangolo, con il relativo sfasamento e il corretto verso di sequenza delle fasi |

Per esempio, nel triangolo, orientando le correnti degli avvolgimenti da U verso V, da V verso W e da W verso U, la corrente di linea entrante in U è \(i_{\mathrm{linea},U}=i_{UV}-i_{WU}\). La stessa relazione si applica ciclicamente agli altri due morsetti.

L’angolo elettrico si conserva da un passo al successivo e si ottiene integrando la frequenza effettiva con segno.

\[
\theta(t)=\theta(t_0)+2\pi\int_{t_0}^{t} f(\tau)\,d\tau
\]

Durante le rampe cambia la velocità di avanzamento dell’angolo. Quando la frequenza cambia segno, si inverte il verso di avanzamento e con esso la sequenza delle fasi. La ricostruzione delle correnti usa anche l’ampiezza e lo sfasamento calcolati allo stesso istante del campione.

Il campionamento delle forme d’onda usa una cadenza uniforme per tutta la prova, calcolata dalla frequenza massima dell’inverter \(F_{\mathrm{max}}\) al suo avvio.

\[
\Delta t_{\mathrm{camp}}=\frac{1}{20 F_{\mathrm{max}}}
\]

Con \(F_{\mathrm{max}}=50\ \mathrm{Hz}\), l’intervallo è 1 ms. Con \(F_{\mathrm{max}}=70\ \mathrm{Hz}\) è circa 0,714 ms. Gli istanti di campionamento seguono il tempo globale simulato attraverso passi, rampe e inversioni.

Per ricostruire un campione interno a un sottointervallo RK4, il modello usa la velocità interpolata linearmente tra i due estremi e i valori effettivi di tensione, frequenza e angolo elettrico all’istante del campione. Da questo punto di funzionamento calcola le correnti istantanee delle due terne. Il feedback RMS di fine passo usa la velocità effettivamente integrata a fine passo.

## 9. Verifiche funzionali

I casi seguenti verificano calcoli e comportamenti concordati. Le tolleranze numeriche per le verifiche di integrazione saranno definite insieme al metodo di calcolo.

| Caso | Condizione | Risultato atteso |
|---|---|---|
| M01 | Campo di targa mancante, numero non finito, poli dispari o collegamento diverso da Y/Δ | Configurazione bloccata e campo identificato |
| M02 | Targa a 50 Hz, 4 poli, con velocità nominale pari a 1500 RPM | Configurazione bloccata |
| M03 | Rendimento pari al 100% | Configurazione bloccata e rendimento indicato |
| M04 | 400 V, 3,4 A, cos φ 0,80, rendimento 70%, con potenza dichiarata 1,50 kW | Stima circa 1,319 kW, scostamento circa 12,1%, avviso e applicazione consentita |
| M05 | Scostamento pari al 10% esatto | Configurazione applicabile senza avviso di potenza |
| M06 | Targa da 400 V, 3,4 A e 50 Hz | Stime come nell’esempio della sezione 4 |
| M07 | Cambiare targa con almeno un campo circuito automatico e uno manuale | Suggerimenti ricalcolati. Cambia il valore effettivo del campo automatico e si conserva quello manuale |
| M08 | Potenza nominale 1,5 kW, rendimento 80%, 1450 RPM | Perdite totali 375 W, quota meccanica 37,5 W e \(B\approx0{,}00162644\ \mathrm{N\,m\,s/rad}\) |
| M09 | A 50 Hz e 4 poli, rotore a 1450 RPM | Velocità sincrona 1500 RPM e scorrimento circa 3,33% |
| M10 | Alimentazione con frequenza non nulla, rotore esattamente sincrono | Coppia elettromagnetica nulla, corrente magnetizzante calcolata |
| M11 | Motore in rotazione, inverter a 0 Hz e 0 V | Corrente e coppia elettromagnetica nulle. Il rotore rallenta per \(B\omega\) |
| M12 | Rampa o inversione all’interno del passo | Il motore usa l’andamento interno. Tutti i risultati di fine passo sono coerenti con lo stesso istante |
| M13 | Alimentazione bilanciata, corrente di 10 A RMS nell’uscita considerata | Tre sinusoidi sfasate di \(120^\circ\), ciascuna con picco circa 14,14 A |
| M14 | Cambio della frequenza durante una rampa | L’angolo resta continuo. La sua velocità di avanzamento segue la frequenza |
| M15 | Uscita inverter 400 V concatenati RMS | Il circuito equivalente a stella usa circa 230,94 V per fase, anche con collegamento fisico a triangolo |
| M16 | Corrente bilanciata di linea di 6 A RMS | In stella 6 A RMS per avvolgimento. In triangolo circa 3,46 A RMS per avvolgimento, con forme d’onda coerenti con le correnti ai morsetti |
| M17 | Ricerca dell’inerzia a 4 poli per 0,12 kW e 0,15 kW | Rispettivamente 0,00029 kg·m² da catalogo e 0,00033 kg·m² da interpolazione |
| M18 | Potenza fuori intervallo o numero di poli assente dalla tabella | Richiesto inserimento manuale di \(J\) |
| M19 | \(F_{\mathrm{max}}=50\ \mathrm{Hz}\), passo generale di 100 ms | 100 nuovi campioni per forma d’onda a 1 ms di distanza nell’intervallo da 0 escluso a 100 ms incluso |
| M20 | Passo generale di 25 ms | Integrazione con sottointervalli da 10, 10 e 5 ms e unico risultato di fine passo |
| M21 | Campione a 3 ms in un sottointervallo di 10 ms, con velocità da 1000 a 1030 RPM | Velocità interpolata di 1009 RPM per il calcolo del campione, con tensione, frequenza e angolo di quell’istante |
| M22 | Nuova simulazione, pausa e ripresa | Nuova prova con stato iniziale a zero e inverter disabilitato. La ripresa conserva tempo, angolo e RPM raggiunti |
| M23 | Modifica di targa, circuito equivalente o inerzia durante esecuzione o pausa | Modifica impedita. Campi consultabili |
| M24 | Parametro manuale del circuito o inerzia non finiti oppure minori o uguali a zero | Campo identificato e ultima configurazione valida conservata |
| M25 | Avviamento e inversione con RK4 a 10 ms, ripetuti a 5 ms | Le curve di RPM e coppia sono confrontate per verificare la risoluzione di integrazione |

## 10. Criteri di accettazione

- I cinque parametri suggeriti sono riproducibili a partire dalla targa e dal profilo approvato.
- La validazione distingue gli errori bloccanti dall’avviso di coerenza della potenza.
- L’inerzia è modificabile e il coefficiente \(B\) è generato automaticamente dal modello.
- Gli RPM sono il risultato della dinamica del rotore. La coppia e le correnti RMS pubblicate sono coerenti con gli RPM e con l’alimentazione alla fine del passo.
- I campioni delle tre correnti sono coerenti con fase, verso di rotazione del campo e stato del motore agli istanti considerati.
- Le correnti di linea e di avvolgimento rispettano la relazione del collegamento selezionato. Il confronto numerico a 5 ms verifica l’idoneità del sottointervallo di integrazione da 10 ms sui motori di riferimento.

## 11. Registro delle decisioni approvate

| ID | Decisione |
|---|---|
| D035 | Modello a circuito equivalente quasi stazionario con dinamica del rotore a vuoto, corrente RMS per fase e ricostruzione delle tre forme d’onda |
| D036 | Cinque parametri del circuito equivalente, visibili e modificabili, con una stima iniziale usata automaticamente |
| D037 | Profilo tipico scalato sulla targa. Aggiornamento automatico delle stime e conservazione dei valori manuali |
| D038 | Basi calcolate usando tensione concatenata, corrente di linea e frequenza nominali |
| D039 | Motore di riferimento da 1,5 kW e coefficiente statorico \(k_{R_1}=0{,}0687\) |
| D040 | Coefficiente rotorico \(k_{R'_2}=0{,}0650\) |
| D041 | Dispersione ripartita 50/50 nei suggerimenti, con \(k_{L_{\sigma1}}=k_{L'_{\sigma2}}=0{,}0810\) |
| D042 | Coefficiente magnetizzante \(k_{L_m}=1{,}5065\) |
| D043 | Numero totale di poli modificabile, intero positivo pari |
| D044 | Nove dati di targa obbligatori. Tensione e corrente inserite dall’utente per il collegamento selezionato |
| D045 | Validazione della targa e avviso non bloccante quando lo scostamento di potenza supera il 10% |
| D046 | Inerzia \(J\) modificabile, con stima da catalogo per poli e potenza simile |
| D047 | Coppia delle perdite meccaniche lineare rispetto alla velocità |
| D048 | Coefficiente \(B\) calcolato dalla targa e non modificabile dall’utente |
| D049 | Quota meccanica stimata pari al 10% delle perdite totali nominali |
| D050 | Alimentazione seguita all’interno del passo e risultati riferiti alla fine del passo |
| D051 | Angolo elettrico continuo e campioni delle tre correnti anche all’interno del passo |
| D052 | Rendimento strettamente minore del 100%. Aggiorna la D045 |
| D053 | Tensione di uscita dell’inverter espressa come tensione concatenata RMS della fondamentale. Conversione in tensione per fase dell’equivalente a stella |
| D054 | Due terne distinte di correnti, di linea e di avvolgimento, con valori RMS e forme d’onda |
| D055 | Alimentazione a monte dell’inverter fuori perimetro. Uscita calcolata secondo V/f e Vmax |
| D056 | Tabella dell’inerzia dalla serie Siemens SIMOTICS GP 1LE1002, catalogo D 81.1 edizione 09/2023, 50 Hz |
| D057 | Inerzia da catalogo o interpolata linearmente a parità di poli. Inserimento manuale fuori intervallo o in assenza dei poli richiesti |
| D058 | Campionamento uniforme delle forme d’onda, con 20 campioni per periodo alla frequenza massima dell’inverter |
| D059 | Integrazione della dinamica del rotore con RK4 |
| D060 | Sottointervalli RK4 da 10 ms, con ultimo sottointervallo accorciato quando serve. Verifica a confronto con sottointervalli da 5 ms |
| D061 | Passo generale predefinito di 20 ms |
| D062 | Passo generale regolabile da 1 a 100 ms, estremi inclusi, a simulazione ferma |
| D063 | Stato iniziale a zero e inverter disabilitato. Stato congelato in pausa e ripreso alla ripartenza. Evoluzione del rotore senza azzeramento durante le manovre dell’inverter |
| D064 | Dati di targa, circuito equivalente e inerzia modificabili solo a simulazione ferma |
| D065 | Resistenze, induttanze e inerzia finite e strettamente positive. In caso di errore si indica il campo e si conserva l’ultima configurazione valida |
| D066 | Per i campioni intermedi si interpola linearmente la velocità tra gli estremi del sottointervallo RK4. Correnti ricalcolate con l’alimentazione e l’angolo del campione |

## 12. Verifiche da completare durante l’implementazione

- Trascrivere e verificare la tabella delle inerzie dell’edizione di catalogo approvata. I valori esemplificativi della sezione 6.1 consentono di verificare la regola di selezione.
- Verificare avviamento e inversione con RK4 a 10 ms usando il confronto a 5 ms. Le tolleranze per valutare le differenze di RPM e coppia saranno definite per i casi di verifica.
- Verificare il campionamento attraverso i confini dei passi e durante l’attraversamento dello zero. Verificare la relazione tra correnti di linea e di avvolgimento in entrambi i versi.

## 13. Riferimenti

- [Specifiche dell’inverter del progetto](Specifica_Funzionale_Inverter.md)
- [Study on Parameter Determination for 1.5 KW AC Induction Motor](https://www.academia.edu/6401914/STUDY_ON_PARAMETER_DETERMINATION_FOR_1_5_KW_AC_INDUCTION_MOTOR), riferimento del profilo elettrico
- [MIT OpenCourseWare, Electric Machines, Chapter 8](https://live.ocw.mit.edu/courses/6-685-electric-machines-fall-2013/0de9b020130c619030b631311d920070_MIT6_685F13_chapter8.pdf), circuito equivalente e coppia
- [U.S. Department of Energy, Premium Efficiency Motor Selection and Application Guide](https://www.energy.gov/sites/prod/files/2014/04/f15/amo_motors_handbook_web.pdf), contesto per la stima delle perdite meccaniche
- [Siemens, catalogo D 81.1, edizione 09/2023](https://www.pr-seed-s.com/cms_wp/wp-content/uploads/2023/09/Motors-D81-1-complete-English-09-2023.pdf#page=188), fonte della tabella delle inerzie SIMOTICS GP 1LE1002
