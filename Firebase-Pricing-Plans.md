![](https://github.com/fangeli/Firebase/blob/master/Screenshots/Firebase%20Pricing%20Plans.PNG)
https://firebase.google.com/docs/database/usage/limits<br>

### Simultaneous connections
A simultaneous connection is equivalent to one mobile device, browser tab, or server app connected to the database. This isn't the same as the total number of users of your app, because your users don't all connect at once. For example, apps with 10 million monthly active users usually have fewer than 100,000 simultaneous connections.

When you start an app that uses the Firebase Database, it creates a persistent connection to the Firebase server. This counts as one active connection on the back-end.

The connection can be broken when:

1. the user hasn't written any data and doesn't have any active listeners for a few minutes (currently 5 minutes, but that could change).
2. you call goOffline() in your code
Whether the app is in the foreground or background is irrelevant to the Firebase SDK. But you could use Android life-cycle events (such as onPause()) to detect such transitions and remove your listeners (to get to condition 1).

Also: when your app is backgrounded, the Android operating system might close the connection from the client to the Firebase back-end at any time. When it does this depends on the version and flavor of Android your device has.

A final option (as fellow Firebaser Doug pointed out in the comments) is to enable automatic resource management. If you enable automatic resource management, the client will essentially call goOffline() when the app goes into the background and goOnline() when it comes back to the foreground.

### cordova-plugin-firebase-database
https://github.com/chemerisuk/cordova-plugin-firebase-database.git
```java

    private void setOnline(final String url, final boolean enabled, final CallbackContext callbackContext) {
        cordova.getThreadPool().execute(new Runnable() {
            @Override
            public void run() {
                if (enabled) {
                    getDb(url).goOnline();
                } else {
                    getDb(url).goOffline();
                }

                callbackContext.success();
            }
        });
    }
```
