# Squeak

A small, opinionated game framework.

<!-- MarkdownTOC autolink="true" -->

- [Squeak Fundamentals](#squeak-fundamentals)
  - [`GameObject`](#gameobject)
  - [`Component`](#component)
  - [`GobsList`](#gobslist)
  - [`EventEmitter`](#eventemitter)
  - [`SceneManager` and `Scene`](#scenemanager-and-scene)
- [Squeak Freebies](#squeak-freebies)
  - [`StateMachine` and `State`](#statemachine-and-state)
  - [`Coroutine` and `CoroutineList`](#coroutine-and-coroutinelist)

<!-- /MarkdownTOC -->


## Squeak Fundamentals

If you squint you might mistake it for an ECS, but it's not: there are no separate systems, only very smart `Component` instances registered with dumb `GameObject` instances.

My intent for the framework is to stay extremely simple and opinionated. It is not made for every game ever.

Nearly everything in the framework has an `update` method. Most things like having an `EventEmitter` instance to listen to.


### `GameObject`

[Here is the source for GameObject][gob].

These are all the things in the game. They are *mostly* containers for [`Component`](#component)s. `Component`s do basically all of the heavy lifting of the game.

`GameObject` has `x` and `y` properties for position. It also has `update` and `draw` methods. You almost never override those, you instead add `Component`s.

The methods to deal with `Component`s are:

  * `add`: Adds an instance of a `Component` to this `GameObject`.
  * `remove`: Removes an instance of a `Component` from this `GameObject`.
  * `has`: Returns `true` if a `Component` of this type is present in this `GameObject`.
    * Remember: pass the type of the `Component`, not the instance.
    * Also: This returns true if there is more than one as well!

`GameObject`s also have lifecycle methods:

  * `gobAdded`: Called when the `GameObject` is added to a `GobsList`.
  * `gobRemoved`: Called when the `GameObject` is removed from a `GobsList`.

`GameObject`s also have `update` and `draw` methods, but they only call the same methods on their contained `Component`s.


### `Component`

[Here is the source for Component][component].

These do all the heavy lifting of the game.

`Component` has two properties, `active` and `removeMe`. `active` defaults to `true`. `removeMe` defaults to `false`.

If `active` is set to `false`, the `update` and `draw` methods of the `Component` will not be called by `GameObject`.

If `removeMe` is set to `true`, this `Component` will be removed after the next update cycle of its parent `GameObject`.

`Component`s most important methods are:

  * `update`: Called every frame, where your game logic happens.
  * `draw`: Called to draw things, where your component draws itself.
  * `debugDraw`: Put the drawing you do to debug the component in here. Nothing calls this normally.

Override `update` to have this `Component` do something every frame.

Override `draw` to have this `Component` draw something every frame. If you need to draw relative to the parent `GameObject` you have access to it via the `parent` property.

`Component`s also have lifecycle methods:

  * `added`: Called when a `Component` instance is added to a `GameObject`.
    * The `GameObject` is set as the `parent` property of the `Component`.
  * `removed`: Called when a `Component` instance is removed from a `GameObject`.
    * The `parent` property is cleared and set to `nil`.
  * `gobAdded`: Called when the `GameObject` this `Component` is a part of is added to a `GobsList`.
  * `gobRemoved`: Called when the `GameObject` this `Component` is a part of is removed from its `GobsList`.


### `GobsList`

[Here is the source for GobsList][gobsList].

It maintains a list of `GameObject`s. Any time this documentation mentions "adding a `GameObject` to the world" it means adding to an instance of `GobsList`.

Each `GameObject` may only be in one `GobsList`. You'll probably screw things up if you add one `GameObject` to multiple `GobsList`s.

The constructor takes an instance of `EventEmitter`. It will emit a `gobAdded` event when a `GameObject` is added to it, and `gobRemoved` when a `GameObject` is removed from it. It will also emit `gobsCleared` when all the `GameObject` instances are cleared from it.

These are the lifecycle methods:

  * `add`: Add a `GameObject` to the list.
  * `remove`: Remove a `GameObject` from this list.
  * `update`: Update every `GameObject` in this list.
  * `draw`: Draw every `GameObject` in this list.

 There are methods to manage the list as well:

  * `clear`: Clears the entire list of `GameObject`s. Calls `gobRemoved` on each one.
  * `findFirst`: Give it a type of `GameObject`. It will return the first one of that type it contains, or `nil` if none are found.


### `EventEmitter`

[Here is the source for EventEmitter][eventEmitter].

It's so helpful to have a top-level event bus for the game that basically everything in the framework takes this as a constructor param.

Events are just strings, e.g. "`playerAdded`" or "`enemyDestroyed`". Listeners are functions.

  * `on`: Subscribe to an event with a listener. Give it additional arguments that will be given to the listener before the arguments from the event itself (great for passing `self`!).
  * `off`: Unsubscribe from an event.
  * `once`: Listen for a signal event emission, then unsubscribe immediately.
  * `emit`: Emit a named event. Will call every matching listener it knows about.
  * `rebroadcast`: Create a listener that will rebroadcast an event.


### `SceneManager` and `Scene`

[Here is the source for SceneManager][sceneManager]. [Here is the source for Scene][scene].

Can't talk about `SceneManager` without talking about `Scene` as well.

A `Scene` could be where the player interacts with the game, or a menu, or a cutscene -- a handy way to portion off bits of your game from other bits of your game to keep things organized. `SceneManager` helps you transition between scenes.

It totally makes sense to have a `Scene` maintain a `GobsList` with a bunch of `GameObject` instances in it. It could call `update` and `draw` on that `GobsList`.

A single instance of `SceneManager` maintains a bunch of `Scene` instances. So far, I've only ever needed one instance of `SceneManager`.

  * `add`: Add a named `Scene` instance to this manager. Sets the `parent` property of the `Scene` instance to itself.
  * `get`: Retrieve a named `Scene` instance from this manager.
  * `switch`: Switch to an already added `Scene` instance. Has to already be in the `SceneManager` instance.
  * `update`: Call `update` on the current scene.
  * `draw`: Call `draw` on the current scene.

`Scene` basically does this too:

  * `update`: Called every frame, the logic for the scene.
  * `draw`: Called every frame, draws the scene.

It also has lifecycle methods:

  * `enter`: Called every time the `Scene` is switched to by its `SceneManager` parent.
  * `leave`: Called every time the `Scene` is switched away from by its `SceneManager` parent.

Since subscribing to events is so common, it also has a helpful utility method:

  * `subscribe`: Given an event name and a handler of the form `self.onWhateverEvent` it will create a listener on its `EventEmitter` instance.


## Squeak Freebies

Extra stuff that isn't core but is probably useful.


### `StateMachine` and `State`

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


### `Coroutine` and `CoroutineList`

[Here is the source for Coroutine][coroutine]. [Here is the source for CoroutineList][coroutineList].

`Coroutine` provides a handy way of inserting scripted behavior to a `GameObject` or a `Scene`.

The `Coroutine` class provides methods for waiting for a set time or waiting for an animation to complete, etc.

Its constructor takes a function that is turned into a coroutine. The function should have this signature:

```lua
function(co, dt)
  -- co:wait(3)
  -- co:waitUntil(...)
end
```

The `co` argument passed to this function is the `Coroutine` instance itself. `dt` is the time parameter and is probably not needed the first time this function is called. Or ever. Still early days on the coroutine stuff.

The coroutine should `yield` so as not to cause an infinite loop or end too quickly. It will be resumed next frame; the two arguments it will be resumed with are `co`, the `Coroutine` instance, and `dt`, the time parameter for the update.

When the coroutine is dead, the `Coroutine`'s `update` method sets its `removeMe` property to `true`.

A `CoroutineList` maintains a list of `Coroutine` instances. As they complete and set their `removeMe` properties to `true` the list will remove the instances from itself.

A `CoroutineList` has an `add` method. The `add` method takes a function that will be passed as the constructor argument to a `Coroutine`. See above for its arguments.




[gob]: https://github.com/drhayes/squeak.lua/blob/main/squeak/gameObject.lua
[component]: https://github.com/drhayes/squeak.lua/blob/main/squeak/component.lua
[gobsList]: https://github.com/drhayes/squeak.lua/blob/main/squeak/gobsList.lua
[eventEmitter]: https://github.com/drhayes/squeak.lua/blob/main/squeak/eventEmitter.lua
[sceneManager]: https://github.com/drhayes/squeak.lua/blob/main/squeak/sceneManager.lua
[scene]: https://github.com/drhayes/squeak.lua/blob/main/squeak/scene.lua
[stateMachine]: https://github.com/drhayes/squeak.lua/blob/main/squeak/stateMachine.lua
[state]: https://github.com/drhayes/squeak.lua/blob/main/squeak/state.lua
[coroutine]: https://github.com/drhayes/squeak.lua/blob/main/squeak/coroutine.lua
[coroutineList]: https://github.com/drhayes/squeak.lua/blob/main/squeak/coroutineList.lua
[love]: https://love2d.org/
[fsm]: https://en.wikipedia.org/wiki/Finite-state_machine
