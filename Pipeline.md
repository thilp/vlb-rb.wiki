Basic [vsh queries](Shell) look like:

```
CommandName arguments...
```

For instance, to retrieve the number of pending jobs in the [MediaWiki's job queue](https://www.mediawiki.org/wiki/Manual:Job_queue) of the French Vikidia:

```
Get-MWAPIData statistics/jobs @fr
→ 49
```

Commands may also return lists or other complex structures:

```
Get-MWAPIData statistics/{articles,jobs} @fr @it
→ fr: { articles: 23019, jobs: 49 }
→ it: { articles: 3734, jobs: 751 }
```

(The two lines above are a [YFI](YFI)-formatted _object_ with two _keys_, `fr` and `it`, which _value_ is in turn an object.)

One might want to produce a more readable, spreadsheet-like output, using the _Format-Table_ formatter:

```
Get-MWAPIData statistics/{articles,jobs} @{fr,it} | Format-Table
→     <articles>  <jobs>
→ fr:      23019      49
→ it:       3734     751
```

Notice how the call to `Format-Table` (which is a command too) is joined to `Get-MWAPIData` by the `|` symbol. The YFI-formatted output could also have been produced explicitly with:

```
Get-MWAPIData statistics/{articles,jobs} @fr @it | Format-YFI
→ fr: { articles: 23019, jobs: 49 }
→ it: { articles: 3734, jobs: 751 }
```

But calling `Format-YFI` is unnecessary since that is the default formatter called by vsh when no other formatter is mentioned.