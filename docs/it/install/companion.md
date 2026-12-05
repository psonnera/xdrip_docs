---
source_hash: 7b1487be80
source_commit: 529b508
---
::: xdrip <img src="../images/hamburger_menu.png" style="zoom:75%;" />
&ensp;Impostazioni  
&emsp;Dati Hardware di origine  
&ensp;&emsp;Companion App
:::

Se usi l'app del produttore, puoi far sì che xDrip ne ricavi i dati del sensore.

Questa funzione è disponibile per:

- app G6/G7 (solo master)
- app 1/1+ e Stelo (solo se l'app mostra la glicemia nelle notifiche)
- app CamAPS (compresa la versione canadese)
- app Guardian, MiniMed, Simplera
- app Eversense
- app Micro tech Aidex, LinX Vista, Equil G
- app Micro tech Diaexpert (Germania) e Smart 2 (Brasile)
- app GlucoRx Vixxa (India)
- app Ottai Sens e Tag
- app Pasta
- app CareSens, iCan e altre app Sinocare
- app Vitatok
- app Glucotech
- app SiSensing Eco (Cina) e SiSensing Companion
- app Diabeloop DBLG2

L'app compagno non deve per forza usare la stessa unità di glicemia di xDrip (dal [5 dicembre 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.12.05)): xDrip riconosce l'unità dal testo della notifica (mmol/L o mg/dL) o dal nome dell'app, altrimenti dal valore stesso: un valore decimale inferiore a 29 viene letto in mmol/L, un numero intero superiore a 29 in mg/dL.

Per le app Omnipod 5 e MiniMed Mobile (UE), xDrip legge anche l'insulina attiva (IoB) dalla notifica dell'app compagno, quando disponibile. Per MiniMed Mobile (UE) funziona qualunque sia la lingua dell'app.

Per usare questa funzione **devi** autorizzare xDrip ad accedere alle notifiche.

xDrip non userà questo accesso per nessun altro scopo che leggere il valore della glicemia dalle notifiche.

::: xdripitem Consentire il permesso


Il permesso è necessario per ricevere dati da altre applicazioni. xDrip non fa nulla al di là di questo scopo. Abilitare xDrip nella schermata successiva  

  &emsp;&emsp;&emsp;&emsp;&emsp;<span style="background-color: white; color: black;">&ensp;OK&ensp;</span>
:::

#### Versioni di Android meno recenti {#older-android-versions}

<img src="./images/Companion1a.png" style="zoom:78%;" />

#### Android 13 e successivi {#android-13-and-above}

<img src="./images/Companion2.png" style="zoom:78%;" />

<img src="./images/Companion3.png" style="zoom:78%;" />

<img src="./images/Companion4.png" style="zoom:78%;" />

#### Consenti accesso alle notifiche disattivato (grigio) {#allow-notification-access-greyed-out}

<img src="./images/Companion5.png" style="zoom:78%;" />

Se non riesci a consentire l'accesso alle notifiche, apri il menu con i tre puntini nelle impostazioni dell'app e scegli Consenti impostazioni con limitazioni (Allow restricted settings).

<img src="./images/Companion6.png" style="zoom:78%;" />

<br>

Riceverai i dati in xDrip quando sono disponibili nell'app e le notifiche dell'app sono visibili sul telefono.

Se non vedi dati e non compare alcun messaggio di errore, potrebbe essere necessario [Inizializza Sensore](../use/startsensor#followers-and-companion-apps).

<br>

[*Ultima modifica 5/12/2026*](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.12.05)
