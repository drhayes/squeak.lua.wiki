[Here is the source for StateMachine][stateMachine]. [Here is the source for State][state].

`StateMachine` is an implementation of a [finite-state machine][fsm] as a `Component`. It contains `State` instances and transitions among them.

Since `StateMachine`s are `Component`s, they have `update` and `draw` methods. These methods forward on to the current `State` instance.

Additionally, if the current `State` returns a string from its `update` method and that string matches the name of a registered `State` instance then the `StateMachine` will `switch` to that new `State`.

A `StateMachine` instance has these methods:

  * `add`: Add a `State` instance to the `StateMachine` by name. If there is no initial state yet, this one is it.
  * `switch`: Switch to a new, named `State` instance.
  * `isInState`: Returns `true` if the current `State` is named what you passed in.

Additionally, `StateMachine` implements this `Component` lifecycle method:

  * `gobAdded`: When the parent `GameObject` is added to the world, the `StateMachine` ensures there is a current `State` instance, using the initial if not already set somehow.

 `State`s implement the following methods:

  * `enter`: Called when the `State` becomes the current `State` of its parent `StateMachine`.
  * `update`: Called every frame.
    * If this method returns a string that matches the name of another state in the parent `StateMachine` the parent `StateMachine` will `switch` to that `State`.
  * `draw`: Draws things every frame.
  * `leave`: Called when the `State` stops being the current `State` of the parent `StateMachine`.



[stateMachine]: https://github.com/drhayes/squeak.lua/blob/main/squeak/stateMachine.lua
[state]: https://github.com/drhayes/squeak.lua/blob/main/squeak/state.lua
[fsm]: https://en.wikipedia.org/wiki/Finite-state_machine
