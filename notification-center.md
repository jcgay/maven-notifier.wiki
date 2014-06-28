#notification-center

![terminal-notifier](http://jeanchristophegay.com/images/notifier.notification-center.success.png)  ![terminal-notifier fail](http://jeanchristophegay.com/images/notifier.notification-center.failure.png)

## Installation

Need to have [terminal-notifier](https://github.com/alloy/terminal-notifier) installed. 

    brew install terminal-notifier

## Maven notifier configuration

In `maven-notifier.properties`, use :

- `notifier.notification-center.path` = terminal-notifier binary path (default: `terminal-notifier`).
- `notifier.notification-center.activate` = Indicate which application should be activated when clicking on terminal-notifier message. See `Info.plist` file inside the application bundle to find the bundle identifier (key: `CFBundleIdentifier`). For example to open [iTerm2](http://www.iterm2.com/#/section/home), use `com.googlecode.iterm2` (default: `com.apple.Terminal`).
- `notifier.notification-center.sound` = Sound to play when the notification is fired. Use `default` to select the default sound. The possible names are listed in Sound Preferences.

