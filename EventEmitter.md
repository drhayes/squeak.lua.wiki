[Here is the source for EventEmitter][eventEmitter].

It's so helpful to have a top-level event bus for the game that basically everything in the framework takes this as a constructor param.

Events are just strings, e.g. "`playerAdded`" or "`enemyDestroyed`". Listeners are functions.

  * `on`: Subscribe to an event with a listener. Give it additional arguments that will be given to the listener before the arguments from the event itself (great for passing `self`!).
  * `off`: Unsubscribe from an event.
  * `once`: Listen for a signal event emission, then unsubscribe immediately.
  * `emit`: Emit a named event. Will call every matching listener it knows about.
  * `rebroadcast`: Create a listener that will rebroadcast an event.


[eventEmitter]: https://github.com/drhayes/squeak.lua/blob/main/squeak/eventEmitter.lua
