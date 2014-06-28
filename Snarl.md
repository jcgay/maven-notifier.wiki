#Snarl

![Snarl](http://jeanchristophegay.com/images/notifier.snarl.success.png)  ![Snarl fail](http://jeanchristophegay.com/images/notifier.snarl.failure.png)

## Snarl configuration

Go into `Snarl Preferences`, `Options`, `Network`.  
`Listen for incoming Growl or Snarl notifications` must be switched to `Yes`.

![Snarl network configuration](http://jeanchristophegay.com/images/notifier.snarl.configuration.network.PNG)

It is also recommended to activate `Applications must register before creating notifications?` and `Only allow password-protected applications?` in the `Security` panel.

![Snarl security configuration](http://jeanchristophegay.com/images/notifier.snarl.configuration.security.PNG)

## Maven notifier configuration

In `maven-notifier.properties`, use :

- `notifier.snarl.host` = the targeted Snarl instance, for example `192.168.1.24` (It is set to `localhost` by default).
- `notifier.snarl.port` = Snarl listening port (set to `9887` by default)
