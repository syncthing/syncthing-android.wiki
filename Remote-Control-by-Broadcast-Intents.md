SyncThing can be controlled externally by sending Broadcast-Intents. Applications like **Tasker**, **Llama** or **Automate** now can _start_ or _stop_ SyncThing on behalf of the user.
Use cases would be to run SyncThing only in special conditions - like at home and charging, or once every night, ...

The following intent actions are available:
* Start SyncThing: com.nutomic.syncthingandroid.action.START
* Stop SyncThing: com.nutomic.syncthingandroid.action.STOP

The intents should be set to 'broadcast' rather than starting an activity of service. Note that some apps, e.g. **Llama**, are sensitive to trailing spaces so be careful not to leave any when entering the action.

Tasker example action to start SyncThing:
* Action: Send Intent
> Action: com.nutomic.syncthingandroid.action.START

> Type: None

> Mime type: [ leave empty ]

> Data: [ leave empty ]

> Extra: [ leave empty ]

> Package: com.nutomic.syncthingandroid

> Class: [ leave empty ]

> Target: Broadcast Receiver

> Description: Start SyncThing

If SyncThing is configured to *Always run in background* those intents are ignored and the configuration in Syncthing takes precedence over the intents – resulting in ignoring them.

For the **Automate** app there is an example-flow available in the Automate-Community that demonstrates the start- and the stop-intent. Search for *SyncThing*. ;-)

Note for developers: If you run a debug build of the app, the correct package name is "com.nutomic.syncthingandroid.debug".

***

***
