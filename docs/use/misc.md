More options are available in this menu.  
If they are hidden here it's probably because you won't need to change them every day, or you should leave them as they are unless instructed differently.

::: xdrip <img src="../images/hamburger_menu.png" style="zoom:75%;" />
&ensp;Settings  
&emsp;&ensp;Less Common settings  
&emsp;&emsp;&emsp;Other Misc. options
:::

##### Run collector in foreground

::: info Note
Since Android 7 support was retired ([12th Jul 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.07.12)) this is no longer a toggle you can turn off.
:::

On Android 8.0 and above (the minimum supported version) xDrip always runs its collector as a foreground service to keep it from being put to sleep by Android. A persistent notification graph is therefore always shown, visible on the lock screen. Since [5th Dec 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.12.05) its header also shows the time of the last reading.

If you'd rather not show the graph, the `Compact Persistent Notification` option in the same menu displays only the current glucose value instead.

::: xdripitem Compact Persistent Notification <span class='symbol'><img src="../images/DIS.png" style="zoom:75%;" /></span>
&ensp;Enable to hide the graph in the notification and display only the current glucose value.
:::

<img src="./images/M-S-LCS15a2.png" style="zoom:75%;" />

##### Engineering mode

Enables features that are potentially dangerous or untested. You do not need it to be enabled for restarting a G5 or an old G6 transmitter (new ones called Firefly can't be restarted). You actually don't need this to be enabled.

::: xdripitem Engineering mode <span class='symbol'><img src="../images/DIS.png" style="zoom:75%;" /></span>
&ensp;Allows changing the most unsafe settings which could break everything!
:::

To enable engineering mode enter or speak the `enable engineering mode` treatment.

You will be reminded monthly that engineering mode is on. Make sure you really need it, else keep it disabled.

<img src="./images/M-S-LCS15b3.png" style="zoom:52%;" />

##### Battery Optimization Prompt 

Should be left **disabled**. xDrip needs [whitelisting](../install/install#authorize-background-activity) and shouldn't be subject to optimization. 

::: xdripitem Battery Optimization prompt <span class='symbol'><img src="../images/DIS.png" style="zoom:75%;" /></span>
&ensp;On Android 6+ ensure battery optimization is switched off (recommended)
:::

##### Samsung Workarounds

Renamed to Wake Workarounds as other devices are not compliant.

##### Wake Workarounds

Fixed a non-compliance with respect to some Android devices, now default for Samsung, Xiaomi, OnePlus, Oppo and Huawei.   
Should be kept **enabled**.

::: xdripitem Wake workarounds <span class='symbol'><img src="../images/EN.png" style="zoom:75%;" /></span>
&ensp;Use workarounds to avoid non-standard Android behavior of some handsets. Without this, collectors usually fail to get data.
:::

Use Excessive Wakelocks is not required. They are additional "wake-up" messages sent by xDrip to your Android device to prevent it from going into sleep mode. 

::: xdripitem Use Excessive Wakelocks <span class='symbol'><img src="../images/DIS.png" style="zoom:75%;" /></span>
Older gratuitous wakelocks which can drain extra battery but might be needed for Nightwatch or Android Wear.
:::

Display Predictive Values (old method) is deprecated. Use [Predictive Simulation](./predictions).

::: xdripitem Display Predictive Values <span class='symbol'><img src="../images/DIS.png" style="zoom:75%;" /></span>
&ensp;Old method - Not Recommended! Attempts to predict readings each minute based on the past few values.
:::

Proper Ongoing is mandatory for devices with Android 8 and above. Only visible with Engineering Mode enabled.

::: xdripitem Proper Ongoing <span class='symbol'><img src="../images/EN.png" style="zoom:75%;" /></span>
Use proper ongoing notification. Disabling this causes collector problems on Android 8+
:::

##### Out of Process Algorithm

[Out Of Process Algorithm](./OOP) enables the integration of an external plugin to give vendor-like BG values for Libre sensors or provide decoding of the Libre 2 EU sensor information.  
If the external app doesn't exist on your phone or doesn't provide the information, xDrip will not display BG.

::: warning
This option should only be enabled if using an Out Of Process algorithm version 1 (OOP1).  
It must be disabled for OOP2.
:::

::: xdripitem Out of process Libre algorithm <span class='symbol'><img src="../images/DIS.png" style="zoom:75%;" /></span>
&ensp;Use an out of process (OOP) Libre algorithm. (BluCon/NFC/LibreAlarm)
:::

##### OOP2

OOP2 is mandatory to handle data from Libre 14 days US, Libre 2/2+ EU.

::: xdripitem OOP2 algorithm calibration
&ensp;Apply xDrip calibration methods on OOP2 data.
:::

You can use OOP2 in different ways:

- No calibration generates vendor-like values (native mode) without the need of calibrating. It doesn't mean that results are not calibrated (raw) but a vendor-like algorithm is applied (like the Libre 1 reader).
- Calibrate based on raw uses the sensor raw data (no temperature correction) like Libre 1. You will use the xDrip calibration algorithm. **Shipped default.**
- Calibrate based on glucose allows you to apply xDrip calibration to native values. Raw data are transformed using the vendor-like algorithm, then fed to the xDrip calibration algorithm.

::: xdripitem OOP2 algorithm calibration
&emsp;No calibration&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;○  
&emsp;Calibrate based on raw&emsp;&emsp;&emsp;●  
&emsp;Calibrate based on glucose (experimental)&nbsp;&emsp;○
:::

Smooth Libre data averages over 5 measurements. This will also delay readings.  
If this option doesn't bring the improvement expected, also try [Smooth Sensor Noise](./display#smooth-sensor-noise).

::: xdripitem Smooth Libre data <span class='symbol'><img src="../images/DIS.png" style="zoom:75%;" /></span>
&ensp;Use average of 5 points to get smoother Libre data
:::

Retrieve Libre History is required for BluCon bridges. Other bridges perform backfilling automatically.

::: xdripitem Retrieve Libre history <span class='symbol'><img src="../images/DIS.png" style="zoom:75%;" /></span>
&ensp;Retrieve missed history from BluCon device when reconnecting to sensor.
:::

Libre 1-minute display is still under development. xDrip displays BG values every 5 minutes. With the [Li3](../install/li3) data source, readings are stored every minute when it's enabled.

::: xdripitem Libre 1-minute <span class='symbol'><img src="../images/DIS.png" style="zoom:75%;" /></span>
&ensp;Accept data at one-minute intervals from Libre. Reboot your phone for changes to take effect.
:::

##### Li3

The Li3 settings (Account ID, Official app, Smooth Li3 readings) are explained on the [Li3](../install/li3#li3-settings) page.

##### 1-min Inter-app broadcast

::: xdripitem 1-min Inter-app broadcast <span class='symbol'><img src="../images/DIS.png" style="zoom:75%;" /></span>
&ensp;Accept data at one-minute intervals from Inter-app broadcast. Reboot your phone for changes to take effect.
:::

Accept readings every minute instead of every 5 minutes from the [Inter-app broadcast](../install/640_670) data source. Reboot the phone after changing it. Since [9th Sep 2026](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.09.09) this no longer requires engineering mode (it was named "640G/Eversense 1-minute" before).

The option below is always greyed out in the app: it cannot be enabled.

::: xdripitem NOT FOR PRODUCTION USE <span class='symbol'><img src="../images/DIS.png" style="zoom:75%;" /></span>
:::

<br>

[*Last modified 5/12/2026*](https://github.com/NightscoutFoundation/xDrip/releases/tag/2026.12.05)