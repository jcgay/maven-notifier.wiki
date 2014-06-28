#notify-send

![notify-send success](http://jeanchristophegay.com/images/notifier.notify-send.success.png)  
![notify-send fail](http://jeanchristophegay.com/images/notifier.notify-send.error_.fail_.png)

## Maven notifier configuration

In `maven-notifier.properties`, use :

- `notifier.notify-send.path` = notify-send binary path (default: `notify-send`).
- `notifier.notify-send.timeout` = the timeout in milliseconds at which to expire the notification (default: `2s`).
