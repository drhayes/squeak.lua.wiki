[Here is the source for Component][component].

These do all the heavy lifting of the game.

`Component` has two properties, `active` and `removeMe`. `active` defaults to `true`. `removeMe` defaults to `false`.

If `active` is set to `false`, the `update` and `draw` and `onMessage` methods of the `Component` will not be called by `GameObject`.

If `removeMe` is set to `true`, this `Component` will be removed after the next update cycle of its parent `GameObject`.

`Component`s most important methods are:

  * `update`: Called every frame, where your game logic happens.
  * `draw`: Called to draw things, where your component draws itself.
  * `debugDraw`: Put the drawing you do to debug the component in here. Nothing calls this normally.

Override `update` to have this `Component` do something every frame.

Override `draw` to have this `Component` draw something every frame. If you need to draw relative to the parent `GameObject` you have access to it via the `parent` property.

Override `onMessage` to have this `Component` respond to messages sent to its parent `GameObject`.

`Component`s also have lifecycle methods:

  * `added`: Called when a `Component` instance is added to a `GameObject`.
    * The `GameObject` is set as the `parent` property of the `Component`.
  * `removed`: Called when a `Component` instance is removed from a `GameObject`.
    * The `parent` property is cleared and set to `nil`.
  * `gobAdded`: Called when the `GameObject` this `Component` is a part of is added to a `GobsList`.
  * `gobRemoved`: Called when the `GameObject` this `Component` is a part of is removed from its `GobsList`.


[component]: https://github.com/drhayes/squeak.lua/blob/main/squeak/component.lua
