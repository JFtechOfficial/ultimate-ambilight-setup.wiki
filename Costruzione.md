Da sorgente a Raspberry Pi, da Raspberry Pi a LEDs. 

Tutti i componenti utilizzati possono essere alimentati dalla stessa power supply a 5V. Consiglio di usarne una da 20A o 30A a seconda della quantità di led utilizzati. Con 200 led e tutti i componenti elettronici connessi alla PSU (compreso un caricabatterie USB usato per il [tablet/telecomando](https://github.com/JFtechOfficial/ultimate-ambilght-setup/wiki/Android-come-telecomando)), considerando che non si dovrebbe mai superare l'80% dell'amperaggio pubblicizzato (soprattutto con PSU di qualità ignota), ho calcolato che 30A sono più che sufficienti per il mio setup.
## Segnale video
I componenti di seguito nominati appartengono alla categoria dell'elettronica di consumo e generalmente sono poco costosi.

Gli input HDMI provenienti da qualsivoglia sorgente (es. console da gaming) entrano nell'auto-switch HDMI.
L'auto switch permette di cambiare automaticamente sorgente quando del segnale viene trasmesso da essa. Da qui il cavo entra nello splitter che duplica il segnale: uno va direttamente al televisore/monitor, l’altro arriva all'HDMI to RCA converter. il segnale video e i segnali audio vengono quindi divisi. Il segnale video (terminale giallo) viene portato in un grabber in quale è collegato al Raspberry Pi via hub USB alimentato esternamente. Uno degli input entranti nello switch è il segnale HDMI proveniente dallo stesso Raspberry Pi.

## Striscia LED
Io ho usato poco meno di 5m di striscia led indirizzabile da 60led/m con chipset APA102. Questo tipo di striscia led ha una freccia lungo tutta la sua lunghezza che indica la direzione in cui viaggerà il segnale su di essa. Permette inoltre di effettuare tagli tra ciascun led (dove è presente il simbolo delle forbici). Inoltre, essendo basata su SPI, può ricevere il segnale generato dal Raspberry Pi senza dover utilizzare un Arduino come intermediario. è consigliato però interporre tra Raspberry e striscia led un level shifter per spostarsi dalla logica a 3,3V dei pin di GPIO a i 5V richiesti dalla striscia (anche se *potrebbe* essere in grado di funzionare senza). Una rule of thumb per questo genere di strisce led è di inserire almeno un punto di alimentazione per ogni 100 led presenti, altrimenti il voltaggio lungo la striscia cade troppo e i colori non vengono riprodotti in maniera corretta dai led (es: il bianco all'inizio della striscia viene riprodotto correttamente, ma più si va avanti e più la luce emessa tende al rosso). Io ho 200 led nel mio setup quindi la cosa più facile è stata quella di portare l'alimentazione anche alla fine della striscia saldando alti due cavi a 5V e GND che poi si andranno a ricongiungere con quelli collegati all'inizio della striscia (Y-split). 


## Level shifter μHAT
Non è obbligatorio (anche se molto consigliato) installare il level shifter. Non è neanche necessario installarlo sotto forma di μHAT, ma questo tipo di formato per il circuito permette un solido collegamento mantenendo un ingombro minimo allo stesso tempo.

***

:arrow_forward: [Installazione](Installazione)