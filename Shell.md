In order to allow for rich interactions with its users, [VikiLinkBot (vlb)](Home) offers a modern shell interface. **What does it mean?**

* **Rich interactions:**
  * Parameterizable [commands](Command) (e.g. quoting, simple argument type system).
  * Combinable commands (e.g. logic, pipes).
  * Commands come with their own, easily discoverable documentation.
* **A modern shell interface:**
  * Commands expect and provide data that is typed ([MIME's Content-Type](https://en.wikipedia.org/wiki/MIME#Content-Type)).
  * Easily reference to previous commands (e.g. “it”).

VikiLinkBot's shell is called **vsh** for brevity. Its architecture is inspired by the [TermKit](https://acko.net/blog/on-termkit) experience and the [PowerShell](https://en.wikipedia.org/wiki/Windows_PowerShell) architecture, while on a much smaller scale.

## Responsibilities

The shell is _not_ responsible for _running_ the [commands](Command): that is the job of vlb's core module, which orchestrates interactions with other related modules such as [authentication](User). The shell is responsible for:
* transforming the user's query into commands, inputs and inter-command links,
* asking the core to run the commands appropriately,
* coming back to the user with its query's output or any error message provided by the core or the shell itself,
* handling user-interface-related issues such as: multiple identical queries issued in a short time, disappearance of the user, etc.

## Features

Here is a list of all vsh features. Command-specific features are detailed on the corresponding command's page.

### Command execution

In any case, vsh expects the user to provide a string of UTF-8 characters that begins with the name of a command followed by a space.

If the provided name does not correspond to any command known to vsh, the appropriate error is immediately returned and no further processing takes place.

Let's assume that the provided name does in fact correspond to a command. First, if that command defines a custom grammar, that grammar is used to parse the remaining text; otherwise vsh's default grammar is used. Whatever extracted tokens are matched with the command's signature and wrapped in the appropriate objects. If the signature does not match the extracted tokens, then an explicit error is raised (the first line of the command's documentation is included in the error message). Otherwise, vsh asks vlb's core to execute the command for that specific user and with the provided argument objects. 

Whatever happens in the core, vsh will get back a structured object defining whether the command ran properly and any related data (such as the command's output or an error message). If the command was the only one in the user query, then the shell translates that answer into [YFI](YFI) and returns it to the user. Otherwise, it carries on with the next query unit, possibly passing it on the command's return value (if both units are linked with a pipe for instance).

### Pipeline

Basic vsh queries look like:

```
CommandName arguments...
```

For instance, to retrieve the number of pending jobs in the MediaWiki's job queue of the French Vikidia:

```
Get-MWAPIData statistics/jobs @fr
→ 49
```

Commands may also return lists or other complex structures:

```
Get-MWAPIData statistics/{articles,jobs} @fr @it
→ fr: { articles: 23019, jobs: 49 }
it: { articles: 3734, jobs: 751 }
```

(The two lines above are a [YFI](YFI)-formatted _object_ with two _keys_, `fr` and `it`, which _value_ is in turn an object.)

One might want to produce a more readable, spreadsheet-like output, using the _Format-Table_ formatter:

```
Get-MWAPIData statistics/{articles,jobs} @{fr,it} | Format-Table
→   <articles>  <jobs>
fr:      23019      49
it:       3734     751
```

Notice how the call to `Format-Table` (which is a command too) is joined to `Get-MWAPIData` by the `|` symbol.

## Main differences with bash/zsh

Being a “multimedia shell” (and mostly an IRC shell), many features found in [bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell))/[zsh](https://en.wikipedia.org/wiki/Z_shell) are absent from vsh — as well as many quirks caused by the dependency over Unixes:

* There is no [curses](https://en.wikipedia.org/wiki/Curses_(programming_library))-equivalent in vsh (e.g. the history must be browsed textually).
* There is no pretty autocompletion _à la zsh_ in vsh (and no autocompletion at all actually, because the bash's one would be a waste of IRC lines).
* [DSLs](https://en.wikipedia.org/wiki/Domain-specific_language) are possible in vsh because queries are parsed according to the grammar provided by the referenced [commands](Command). E.g. no need to quote regexps.
* There is no concept of _redirection_ (except through pipes) in vsh.