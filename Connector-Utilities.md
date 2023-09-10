# Signal Connecting

https://github.com/NodotProject/nodot/assets/623463/06e65dd1-1c3e-46ef-b8c8-fca99bd1228e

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

# Other Connectors

[**StateConnector**](https://nodotproject.github.io/nodot/#/index?id=-stateconnector) Connects state changes to methods.

![image](https://github.com/NodotProject/nodot/assets/623463/680e84f1-1374-4886-a271-93c140ac2f07)

[**InputActionConnector**](https://nodotproject.github.io/nodot/#/index?id=-inputactionconnector) executes a method and triggers a signal when an input action is pressed.

![image](https://github.com/NodotProject/nodot/assets/623463/3021a0e4-0955-4379-8acf-0be460fd37cc)

[**WindowSizeConnector**](https://nodotproject.github.io/nodot/#/index?id=-windowsizeconnector) updates a node size to be the current viewport size.

![image](https://github.com/NodotProject/nodot/assets/623463/27a64d0f-8ca2-4dad-bde5-f934ae8aac6e)
