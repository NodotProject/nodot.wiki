# Signals

In Nodot, you have the concept of `local` and `global` signals.

- Local signals are traditional [Godot signals](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html) that are triggered by Nodes and can be `connected` to other nodes using the Godot editor or in GDScript.
- Global signals are stored and managed in the [GlobalSignal](https://github.com/NodotProject/nodot/blob/main/addons/nodot/autoload/GlobalSignal.gd) autoload script. Any node can trigger or connect to a global signal through it's [simple API](https://nodotproject.github.io/nodot/#/index?id=globalsignal).

Nodot includes a number of nodes to assist with creating logic to connect signals and node methods (`functions`). There are many use cases where writing code may not be necessary and you can instead use one of the following helper Nodes.

- [SignalConnector](https://nodotproject.github.io/nodot/#/index?id=-signalconnector) Connects local or global signals to methods
- [LocalToGlobalSignalProxy](https://nodotproject.github.io/nodot/#/index?id=-localtoglobalsignalproxy) proxies local signals to global signals

When working with these helpers, make sure that if the signal is sending arguments, that the handling method should accept the same configuration of arguments. If it doesn't, use the `Argument Binding` setting on the `SignalConnector` to remove unwanted arguments from the signal.

**Gotchas**

- The connector nodes cannot connect signals to methods on `built-in` scripts.