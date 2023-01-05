[Here is the source for SceneManager][sceneManager]. [Here is the source for Scene][scene].

Can't talk about `SceneManager` without talking about `Scene` as well.

A `Scene` could be where the player interacts with the game, or a menu, or a cutscene -- a handy way to portion off bits of your game from other bits of your game to keep things organized. `SceneManager` helps you transition between scenes.

It totally makes sense to have a `Scene` maintain a `GobsList` with a bunch of `GameObject` instances in it. It could call `update` and `draw` on that `GobsList`.

A single instance of `SceneManager` maintains a bunch of `Scene` instances. So far, I've only ever needed one instance of `SceneManager`.

  * `add`: Add a named `Scene` instance to this manager. Sets the `parent` property of the `Scene` instance to itself.
  * `get`: Retrieve a named `Scene` instance from this manager.
  * `switch`: Switch to an already added `Scene` instance. Has to already be in the `SceneManager` instance.
  * `push`/`pop`: If you need to remember what `Scene` you were in and get back there, use these methods instead of `switch`. The classic example is a pause menu -- it needs to drop the player right back where they were and not swap scenes out entirely. Calling `push` will not cause the current `Scene` to `leave` first!
  * `update`: Call `update` on the current scene.
  * `draw`: Call `draw` on the current scene.
  * `inScene`: Pass the name of a scene and it will return `true` if that scene is the current one.

`SceneManager` emits events when switching scenes:
  * `beforeSceneChange`: emitted before switching scenes. It will send the scene it is switching to as an argument to the event.

Note that the `SceneManager` will transition after a `draw` only! That way there's no `draw` call to a `Scene` that hasn't had its `update` method called.

`Scene` basically does this too:

  * `update`: Called every frame, the logic for the scene.
  * `draw`: Called every frame, draws the scene.

It also has lifecycle methods:

  * `enter`: Called every time the `Scene` is switched to by its `SceneManager` parent.
  * `leave`: Called every time the `Scene` is switched away from by its `SceneManager` parent.

Since subscribing to events is so common, it also has a helpful utility method:

  * `subscribe`: Given an event name and a handler of the form `self.onWhateverEvent` it will create a listener on its `EventEmitter` instance.

The `SceneManager` has a bunch of methods you might need that will call the current `Scene` instance:

  * `resize`
  * `keypressed`
  * `keyreleased`
  * `gamepadpressed`
  * `gamepadreleased`
  * `mousemoved`
  * `mousepressed`
  * `mousereleased`


[sceneManager]: https://github.com/drhayes/squeak.lua/blob/main/squeak/sceneManager.lua
[scene]: https://github.com/drhayes/squeak.lua/blob/main/squeak/scene.lua
