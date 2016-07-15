In order to allow for rich interactions with its users, [VikiLinkBot (vlb)](Home) offers a modern shell interface. **What does it mean?**

* **Rich interactions:**
  * Parameterizable [commands](Command) (e.g. quoting, simple argument type system).
  * Combinable commands (e.g. logic, pipes).
  * Commands come with their own, easily discoverable documentation.
* **A modern shell interface:**
  * Commands expect and provide data that is typed ([MIME's Content-Type](https://en.wikipedia.org/wiki/MIME#Content-Type)).
  * Easily reference to previous commands (e.g. “it”).

VikiLinkBot's shell is called vsh for brevity.

## Responsibilities

The shell is _not_ responsible for _running_ the [commands](Command): that is the job of vlb's core module, which orchestrates interactions with other related modules such as [authentication](User). The shell is responsible for:
* transforming the user's query into commands, inputs and inter-command links,
* asking the core to run the commands appropriately,
* coming back to the user with its query's output or any error message provided by the core or the shell itself,
* handling user-interface-related issues such as: multiple identical queries issued in a short time, disappearance of the user, etc.

The architecture of vlb's shell is inspired by the [TermKit](https://acko.net/blog/on-termkit) experience, while on a much smaller scale.

## Main differences with bash/zsh

Being a “multimedia shell” (and mostly an IRC shell), many features found in [bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell))/[zsh](https://en.wikipedia.org/wiki/Z_shell) are absent from vsh — as well as many quirks caused by the dependency over Unixes:

* There is no [curses](https://en.wikipedia.org/wiki/Curses_(programming_library))-equivalent in vsh (e.g. the history must be browsed textually).
* There is no pretty autocompletion _à la zsh_ in vsh (and no autocompletion at all actually, because the bash's one would be a waste of IRC lines).
* [DSLs](https://en.wikipedia.org/wiki/Domain-specific_language) are possible in vsh because queries are parsed according to the grammar provided by the referenced [commands](Command). E.g. no need to quote regexps.