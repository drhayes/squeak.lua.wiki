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



[sceneManager]: https://github.com/drhayes/squeak.lua/blob/main/squeak/sceneManager.lua
[scene]: https://github.com/drhayes/squeak.lua/blob/main/squeak/scene.lua
