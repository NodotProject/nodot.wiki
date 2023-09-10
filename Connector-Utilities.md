# Signals

In Nodot, you have the concept of `local` and `global` signals.

- Local signals are traditional [Godot signals](https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html) that are triggered by Nodes and can be `connected` to other nodes using the Godot editor or in GDScript.
- Global signals are stored and managed in the [GlobalSignal](https://github.com/NodotProject/nodot/blob/main/addons/nodot/autoload/GlobalSignal.gd) autoload script. Any node can trigger or connect to a global signal through it's [simple API](https://nodotproject.github.io/nodot/#/index?id=globalsignal). This is specifically useful when the nodes are separated across different scenes. While very useful, it's important to ensure your global signal names are specific so that you don't accidentally create the same signal name twice (it happens), especially at scale and especially when there is more than one dev.

Nodot includes a number of nodes to assist with creating logic to connect signals and node methods ([functions](https://gdscript.com/tutorials/functions/)). There are many use cases where writing code may not be necessary and you can instead use one of the following helper Nodes.

[**SignalConnector**](https://nodotproject.github.io/nodot/#/index?id=-signalconnector) Connects local or global signals to methods
![image](https://github.com/NodotProject/nodot/assets/623463/aa30afa6-22eb-49b5-bf62-1e52f2c823b1)

**Gotcha**: The connector nodes cannot connect signals to methods on `built-in` scripts.

[**LocalToGlobalSignalProxy**](https://nodotproject.github.io/nodot/#/index?id=-localtoglobalsignalproxy) proxies local signals to global signals
![image](https://github.com/NodotProject/nodot/assets/623463/ac4e43a1-3fd0-4984-9e61-6591a65d6f3f)


When working with these helpers, make sure that if the signal is sending arguments, that the handling method should accept the same configuration of arguments. If it doesn't, use the `Argument Binding` setting on the `SignalConnector` to remove unwanted arguments from the signal.