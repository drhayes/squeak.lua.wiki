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



[gobsList]: https://github.com/drhayes/squeak.lua/blob/main/squeak/gobsList.lua
