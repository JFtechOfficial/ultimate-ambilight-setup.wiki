# Un telecomando smart
Per sfruttare al meglio le features dell'**Ultimate Ambilight Setup** ho riadattato un vecchio tablet Android al solo scopo di fare da telecomando per il sistema di intrattenimento. Ecco come l'ho configurato per avere il controllo su tutti i componenti e, allo stesso tempo, avere una batteria che dura fino a un mese (si, hai letto bene, 1 mese):

## Telecomando Kodi
Utilizzare un'app per comandare Kodi è molto comodo: facilita l'inserimento del testo durante le ricerche, permette un controllo più granulare e specifico a seconda del contesto e dà la possibilità di inviare contenuti a Kodi.
Le migliori opzioni sono:
* [kore](https://play.google.com/store/apps/details?id=org.xbmc.kore)
* [yatse](https://play.google.com/store/apps/details?id=org.leetzone.android.yatsewidgetfree)

(è necessario abilitare il controllo da app esterne dalle impostazioni di Kodi)

## Telecomando Hyperion
Per lanciare effetti, cambiare colore o rimuovere effetti/colori precedentemente applicati si può utilizza alternativamente:
* [hyperion remote](https://play.google.com/store/apps/details?id=nl.hyperion.hyperionfree) 
* altro hyperion remote (compatibile con vecchi dispositivi, non più presente sul PlayStore)
* [hyperion remote web](http://gamadril.github.io/hyperion-remote/) via scorciatoia di Chrome (compatibile con vecchi dispositivi)

## Google Assistant
Se hai seguito la [guida per comandare Hyperion con Google Assistant](Google-Assistant), allora può essere utile integrare l'assistente vocale nel tablet/telecomando. Si può utilizza alternativamente l'app:
* [Google](https://play.google.com/store/apps/details?id=com.google.android.googlequicksearchbox)/[Google Assistant](https://play.google.com/store/apps/details?id=com.google.android.apps.googleassistant)
* [Allo](https://play.google.com/store/apps/details?id=com.google.android.apps.fireball) (compatibile con vecchi dispositivi). La prima volta è necessario lanciare l'app e avviare una chat con l'Assistente Google. Dopo di ciò la chat rimarrà salvata nell'app e sarà possibile comunicare con Google Assistant anche con la voce (all'interno di Allo). Installando [Allistant](https://github.com/arunkumar9t2/allistant) è possibile avviare direttamente la chat con l'assistente vocale (un tap di meno da fare!)

## Raspberry Pi Manager
Per monitorare il proprio Raspberry Pi (utilizzo CPU, RAM, Storage, ecc.) da remoto l'app che utilizzo è:
* [RaspManager](https://play.google.com/store/apps/details?id=com.cea.raspmanager) oltre al monitoraggio delle stats di sistema permette di inviare comandi tramite SSH, gestire manualmente GPIO, accedere al filesystem e comandare la videocamera (se ce ne è una collegata)

Ne esistono molte altre molto simili, ma questa è l'app più semplice e allo stesso tempo completa che ho trovato.

## Root
Le seguenti applicazioni necessitano dei premessi di root per funzionare, ma meritano lo sforzo:
* [allStream](https://play.google.com/store/apps/details?id=com.kineticgamestudios.airtunes.android) in combo con brani salvati in locale e/o Spotify (o qualsiasi altra app che possa riprodurre audio in realtà) permette di ascoltare musica su Kodi via airPlay (una volta che quest'ultimo è stato abilitato dalle impostazioni di Kodi stesso)
* [System app remover](https://play.google.com/store/apps/details?id=com.jumobile.manager.systemapp) permette di rimuovere app non utili all'impiego del dispositivo come telecomando, recuperando spazio prezioso e, a volte, anche RAM precedentemente occupata dal relativo processo. Elimina le app solo quando sei sicuro di non danneggiare il funzionamento del device
* [f.lux](https://play.google.com/store/apps/details?id=com.justgetflux.flux) permette di filtrare la luce blu che proviene dallo schermo del dispositivo durante le ore notturne per non affaticare gli occhi in un contesto di scarsa illuminazione anche sui dispositivi che non possiedono questa funzionalità (è consigliato inoltre uno sfondo dai colori scuri)
* Apps/impostazioni di risparmio energetico cambiano a seconda del dispositivo/versione di Android. Su Jelly Bean uso:
* * [Greenify](https://play.google.com/store/apps/details?id=com.oasisfeng.greenify) (xposed) permette di applicare alle app la modalità doze anche su dispositivi che non la supportano. Inoltre è possibile attivare la modalità doze in maniera più aggressiva
* * [BootManager](https://play.google.com/store/apps/details?id=de.defim.apk.bootmanager) (xposed) permette di impedire alle app (es. Spotify) di avviarsi al boot
* * [Power Nap](https://play.google.com/store/apps/details?id=net.jzhang.powernap) (xposed) permette di risparmiare batteria quando il dispositivo è inattivo riducendo i consumi quasi a zero

## Caminetto
anche se non hai seguito la [guida per comandare Hyperion con Google Assistant](Google-Assistant), è possibile configurare la modalità caminetto andando su youtube tramite Chrome (imposta la visualizzazione "Sito desktop" da Chrome, se necessario), scegliendo un video di un caminetto acceso (es: https://m.youtube.com/watch?v=ZW6NmUsok2c ), o di quello che più preferisci, e selezionando "Aggiungi a schermata Home" da Chrome. In questo modo verrà aggiunta una nuova icona nella schermata Home che, una volta lanciata, riporta al video scelto. Quindi da Chrome sarà necessario andare su "condividi" e scegliere l'app [Telecomando Kodi](#telecomando-kodi) che hai installato per riprodurre il video su Kodi

## Launcher
per avere non solo le funzionalità, ma anche il look n feel di un telecomando consiglio l'installazione di Nova launcher, un launcher Andorid molto noto per la sula leggerezza, fluidità e possibilità di customizzazione. Le impostazioni che consiglio sono:
* nessuna lockscreen
* fast animations
* homescreen con griglia ristretta per accomodare solamente le icone delle app necessarie trattate in questa pagina
* cambio icona caminetto (da quella impostata da Chrome a una più rappresentativa)
* cambio nome delle icone (dal nome di default delle app a uno più chiaro per tutti i componenti della famiglia)
* gesture control
* dark mode
* nascondi apps
* blocco modifiche apps

***

:arrow_forward: [Pulsanti](Pulsanti)

:arrow_forward: [Google Assistant](Google-Assistant)

:arrow_forward: [Addon Kodi](Addon-Kodi)

:arrow_forward: [Ventola](Ventola)