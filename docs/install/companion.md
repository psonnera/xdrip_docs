::: xdrip <img src="../images/hamburger_menu.png" style="zoom:75%;" />
&ensp;Settings  
&emsp;Hardware Data Source  
&ensp;&emsp;Companion App
:::

If you're using the vendor app, you can have xDrip get sensor data from it.

This feature is available for:

- G6/G7 (master only) apps
- 1/1+ and Stelo (only if the app shows BG notifications) apps
- CamAPS app (including Canada version)
- Guardian, MiniMed, Simplera apps
- Eversense apps
- Micro tech Aidex, LinX Vista, Equil G apps
- Micro tech Diaexpert (Germany) and Smart 2 (Brazil) apps
- GlucoRx Vixxa (India) app
- Ottai Sens and Tag apps
- Pasta app
- CareSens, iCan and other Sinocare apps
- Vitatok app
- Glucotech app
- SiSensing Eco (China) and SiSensing Companion apps
- Diabeloop DBLG2 app

The companion app does not need to use the same glucose unit as xDrip (since [5th Dec 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.12.05)): xDrip recognizes the unit from the notification text (mmol/L or mg/dL) or the app name, otherwise from the value itself: a decimal value below 29 is read as mmol/L, a whole number above 29 as mg/dL.

For the Omnipod 5 and MiniMed Mobile (EU) apps, xDrip also reads Insulin on Board (IoB) from the companion app notification when available. For MiniMed Mobile (EU) this works whatever the app language.

In order to use this feature you **must** authorize xDrip to access notifications.

xDrip will not use this access for any other purpose than reading the glucose value from notifications.

::: xdripitem Please allow permission


Permission is needed to receive data from other applications. xDrip does not do anything beyond this scope. Please enable xDrip on the next screen.  

  &emsp;&emsp;&emsp;&emsp;&emsp;<span style="background-color: white; color: black;">&ensp;OK&ensp;</span>
:::

#### Older Android versions

<img src="./images/Companion1a.png" style="zoom:78%;" />

#### Android 13 and above

<img src="./images/Companion2.png" style="zoom:78%;" />

<img src="./images/Companion3.png" style="zoom:78%;" />

<img src="./images/Companion4.png" style="zoom:78%;" />

#### Allow notification access greyed out

<img src="./images/Companion5.png" style="zoom:78%;" />

If you cannot allow notification access, check the three dots menu in the app settings and choose Allow restricted settings.

<img src="./images/Companion6.png" style="zoom:78%;" />

<br>

You will get data in xDrip when available in the app and notifications from the app are visible on the phone.

If no data is visible and no error message pops up you might need to [Start sensor](../use/startsensor#followers-and-companion-apps).

<br>

[*Last modified 5/12/2026*](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.12.05)
