#Pushbullet

![pushbullet success](http://jeanchristophegay.com/images/notifier.pushbullet.success.png)
![pushbullet failure](http://jeanchristophegay.com/images/notifier.pushbullet.failure.png)

## Maven notifier configuration

In `maven-notifier.properties`, use :

- `notifier.pushbullet.apikey` = api key, get your access token [here](https://www.pushbullet.com/account).
- `notifier.pushbullet.device` = device iden, if empty, it will send a notification to all your devices

Find your available devices iden with:

    curl -u <your_access_token_here>: https://api.pushbullet.com/v2/devices

