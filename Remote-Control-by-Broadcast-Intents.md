Syncthing can be controlled externally by sending Broadcast-Intents. Applications like **Tasker**, **Llama** or **Automate** now can _start_ or _stop_ Syncthing on behalf of the user.
Use cases would be to run Syncthing only in special conditions - like at home and charging, or once every night, ...

Sending an intent with the action-string `com.nutomic.syncthingandroid.action.START` will start Syncthing.

Syncthing can be stopped by sending an intent with the action-string `com.nutomic.syncthingandroid.action.STOP`. 

The intents should be set to 'broadcast' rather than starting an activity of service. Note that some apps, e.g. **Llama**, are sensitive to trailing spaces so be careful not to leave any when entering the action.

If Syncthing is configured to *Always run in background* those intents are ignored and the configuration in Syncthing takes precedence over the intents – resulting in ignoring them.

For the **Automate** app there is an example-flow available in the Automate-Community that demonstrates the start- and the stop-intent. Search for *Syncthing*. ;-)

