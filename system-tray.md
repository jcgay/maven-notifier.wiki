#System Tray

During the build an icon ![Build Icon](http://jeanchristophegay.com/images/notifier.system.tray_.building.png) is displayed in the System Tray. At the end the icon reflects the build status and a notification is sent.  
![System Tray success](http://jeanchristophegay.com/images/notifier.system.tray_.success.png)  ![System Tray fail](http://jeanchristophegay.com/images/notifier.system.tray_.fail_.png)

## Maven notifier configuration

In `maven-notifier.properties`, use :

- `notifier.system-tray.wait` = Java SystemTray notification display time in second. (default: `2s`)

