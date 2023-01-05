[Here is the source for StateMachine][stateMachine]. [Here is the source for State][state].

`StateMachine` is an implementation of a [finite-state machine][fsm] as a `Component`. It contains `State` instances and transitions among them.

Since `StateMachine`s are `Component`s, they have `update` and `draw` methods. These methods forward on to the current `State` instance. The `State` instance will receive the `dt` param for elapsed time as well as a `fireEvent` function argument.

To create a `StateMachine`, you must pass it the transition table of your states and events. The `StateMachine` instance will use it mostly for validation: it makes sure that every state is defined and that no unknown events are fired when it is running inside its `GameObject` parent.

The transition table looks like this:

```
{
  walking = { shoot = 'shooting', scared = 'hiding', },
  shooting = { scared = 'hiding', stop = 'walking', },
  hiding = { stop = 'walking', },
}
```

This state machine expects three states named `walking`, `shooting`, and `hiding`. It also knows about three events: `shoot`, `scared`, and `stop`. If it is in the state `walking`, firing the event `shoot` will transition it to the `shooting` state.

Notice that if the state machine receives the event `scared` while in the `hiding` state nothing will happen. This is by design.

A `StateMachine` instance has these methods:

  * `add`: Add a `State` instance to the `StateMachine` by name. If there is no initial state yet, this one is it.
  * `fireEvent`: Fire one of the events from the previously defined state transition diagram. Will make the state machine transition to a new state if that transition is defined.
  * `isInState`: Returns `true` if the current `State` is named what you passed in.
  * `addTransition`: Add a transition dynamically after the state machine is instantiated. Call it with the `eventName`, the `fromState`, and the `toState` to create the new transition.
  * `removeTransition`: Removes a transition dynamically from the state machine. Call it with the `state` name and the `eventName` whose transition is being removed.
  * `subscribe` and `unsubscribe`. Convenience methods for using the built-in `EventEmitter` instance.

A `StateMachine` also maintains an `event` property. This is an instance of `EventEmitter` that will fire the events that are fired into the `StateMachine`, but only if they are valid and caused a state transition.

Additionally, `StateMachine` implements this `Component` lifecycle method:

  * `gobAdded`: When the parent `GameObject` is added to the world, the `StateMachine` validates itself against the state transition diagram, ensuring that every defined state is present.

 `State`s implement the following methods:

  * `enter`: Called when the `State` becomes the current `State` of its parent `StateMachine`.
  * `update`: Called every frame. `update` receives the `fireEvent` method of its parent `StateMachine` instance as the second parameter to this method. Use this to transition the `StateMachine` from within a `State`s update method.
  * `draw`: Draws things every frame.
  * `leave`: Called when the `State` stops being the current `State` of the parent `StateMachine`.



[stateMachine]: https://github.com/drhayes/squeak.lua/blob/main/squeak/components/stateMachine.lua
[state]: https://github.com/drhayes/squeak.lua/blob/main/squeak/components/state.lua
[fsm]: https://en.wikipedia.org/wiki/Finite-state_machine
