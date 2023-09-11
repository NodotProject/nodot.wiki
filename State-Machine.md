The Nodot framework introduces the `[StateMachine](https://nodotproject.github.io/nodot/#/index?id=-statemachine)` to manage and transition between different game states. Transitions are set up using specific functions. It's also possible to monitor state changes by connecting to a signal that notifies of transitions between old and new states.

Furthermore, the Nodot framework offers the `[StateHandler](https://nodotproject.github.io/nodot/#/index?id=-statehandler)` node, designed to control specific states stemming from a `StateMachine`.

---

## 5. Using the StateHandler Node:

The `StateHandler` node in the Nodot framework is designed to handle specific events from a `StateMachine`. It allows developers to associate specific logic with individual states and makes it easy to manage and execute code for these states.

### 5.1 Basic Setup:

#### 5.1.1 Enable/Disable StateHandler:

By default, a `StateHandler` node is enabled. You can control its operation with the `enabled` property:
```gdscript
@export var enabled : bool = true
```

#### 5.1.2 Linking to a StateMachine:

To make the `StateHandler` work, you need to link it to an instance of `StateMachine` using the `sm` variable:
```gdscript
@export var sm: StateMachine
```

### 5.2 Registering and Handling States:

#### 5.2.1 Registering States:

Use the `register_handled_states` function to specify which states this `StateHandler` should manage:
```gdscript
register_handled_states(["State1", "State2"])
```

#### 5.2.2 Checking Handled States:

To verify if a particular state is managed by this `StateHandler`, use the `handles_state` function:
```gdscript
var is_handled = handles_state("State1")
```

### 5.3 Implementing Logic:

The `StateHandler` node provides several functions you can override to implement your logic:

- `ready()`: Logic when the node becomes ready.
- `physics(delta: float)`: Logic for every physics frame.
- `process(delta: float)`: Logic for every process frame.
- `input(event: InputEvent)`: Logic for input events.
- `state_updated(old_state: int, new_state: int)`: Logic when the state is updated.

Override these methods in your script to add custom behavior. For example:
```gdscript
func state_updated(old_state: int, new_state: int) -> void:
    if new_state == "State1":
        # Do something for State1
```

### 5.4 Additional Configurations:

- `ignore_handled_states`: If set to `true`, the `StateHandler` will ignore the states it is set to handle. By default, this is `false`.

---

With the `StateHandler` node, developers can modularly design logic for individual states, making game state management organized and efficient. Combined with the `StateMachine`, it provides a comprehensive solution to state handling in the Nodot framework.

# Use Case

### Walking State:

**StateMachine** defines the walking state, typically triggered when arrow keys or gamepad direction controls are pressed.

**StateHandler for Walking:** 
The `StateHandler` node dedicated to the walking state would manage the character's walking animations, sounds, and speed. 

- If the walking state is entered, this handler would play the walking animation, loop footstep sounds, and modify the character's horizontal velocity. 
- If the walking state is exited, it would stop the walking animation and footstep sounds, and possibly blend into another animation, such as idle or jump.

### Jumping State:

**StateMachine** triggers the jumping state when the jump button is pressed.

**StateHandler for Jumping:**
This `StateHandler` would manage everything related to the character's jump.

- On entering the jumping state, it would play the jump animation, play a jump sound, and add an upward force or velocity to the character for the jump. 
- On exiting the jump state, it would manage the transition, either blending back into a falling animation until the character lands or directly into the walking or idle states.

In conclusion, while the `StateMachine` efficiently defines the broad state changes based on user input and game environment, the `StateHandler` nodes for each state handle the granular details, ensuring that animations, sounds, physics interactions, and other gameplay mechanics are managed appropriately for the current state.