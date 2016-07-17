Pipelines are a way to make a [vsh query](Shell) in which **the input of a command comes from the output of another command**. The term _pipeline_ refers to that way of “branching” the input and output “pipes” of the commands so that data can “flow” from one to the other.

The concept of pipelines in vsh comes from Unix shells such as [bash](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) and [zsh](http://zsh.sourceforge.net/Doc/Release/Shell-Grammar.html#Simple-Commands-_0026-Pipelines), and even more so from [PowerShell](https://msdn.microsoft.com/en-us/powershell/scripting/getting-started/fundamental/understanding-the-windows-powershell-pipeline) since vsh's pipelines, like PowerShell's, transmit objects instead of raw bytes.

A basic vsh query looks like:

```powershell
CommandName arguments...
```

For instance, to retrieve the number of pending jobs in the [MediaWiki's job queue](https://www.mediawiki.org/wiki/Manual:Job_queue) of the French Vikidia:

```powershell
Get-MWAPIData statistics/jobs @fr
→ jobs: 49
```

Commands may also return lists or other complex structures:

```powershell
Get-MWAPIData statistics/{articles,jobs} @fr @it
→ fr: { articles: 23019, jobs: 49 }
→ it: { articles: 3734, jobs: 751 }
```

(The two lines above are a [YFI](YFI)-formatted _object_ with two _keys_, `fr` and `it`, which _value_ is in turn an object.)

One might want to produce a more readable, spreadsheet-like output, using the _Format-Table_ formatter:

```powershell
Get-MWAPIData statistics/{articles,jobs} @fr @it | Format-Table
→     <articles>  <jobs>
→ fr:      23019      49
→ it:       3734     751
```

Notice how the call to `Format-Table` (which is a command too) is joined to `Get-MWAPIData` by the `|` symbol. The YFI-formatted output could also have been produced explicitly with:

```powershell
Get-MWAPIData statistics/{articles,jobs} @fr @it | Format-YFI
→ fr: { articles: 23019, jobs: 49 }
→ it: { articles: 3734, jobs: 751 }
```

(But calling `Format-YFI` is unnecessary since that is the default formatter called by vsh when no other formatter is mentioned.)

It seems clear that, since `Format-Table` **expects** that it will be provided with input data, that command should never be the first one of a pipeline:

```powershell
Format-Table
↯ error: Format-Table expects input, none provided
```

So pipelines highlight the fact that there are **two kinds of commands**:
* **producers** that _produce_ data (like `Get-MWAPIData`, and other `Get-` commands);
* **consumers** that _transform_ data (like `Format-Table` and `Format-YFI`).

There are other interesting consumer commands for working with pipes:

```powershell
Get-MWAPIData statistics @fr @it | Select-Object @it admins
→ it: { admins: 11 }
```

```powershell
Get-MWAPIData statistics @fr @it | Where-Object admins >= 20 | Select-Object jobs
→ fr: { jobs: 49 }
```

These SQL/LINQ/PowerShell-like features allow easy and powerful data manipulations in vsh.