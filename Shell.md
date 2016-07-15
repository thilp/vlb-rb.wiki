In order to allow for rich interactions with its users, [VikiLinkBot (vlb)](Home) offers a modern shell interface. **What does it mean?**

* **Rich interactions:**
  * Parameterizable commands (e.g. quoting, simple argument type system).
  * Combinable commands (e.g. logic, pipes).
  * Commands come with their own, easily discoverable documentation.
* **A modern shell interface:**
  * Commands expect and provide data that is typed ([MIME's Content-Type](https://en.wikipedia.org/wiki/MIME#Content-Type)).
  * Easily reference to previous commands (e.g. “it”).

The shell is _not_ responsible for _running_ the commands: that is the job of vlb's core module, which orchestrates interactions with other related modules such as [authentication](User). The shell is responsible for:
* transforming the user's query into commands, inputs and inter-command links,
* asking the core to run the commands appropriately,
* coming back to the user with its query's output or any error message provided by the core or the shell itself,
* handling user-interface-related issues such as: multiple identical queries issued in a short time, disappearance of the user, etc.

The architecture of vlb's shell is inspired by the [TermKit](https://acko.net/blog/on-termkit) experience, while on a much smaller scale.