### Backslashes

In Plover, only `\` characters in the definition that causes ambiguity must be escaped. See [the Plover wiki](https://github.com/openstenoproject/plover/wiki/Dictionary-Format#escaping-special-characters) for some examples.

In Dotterel, all backslashes must be escaped.

Example:

* `{^\^}` outputs a backslash with not space around in Plover, but outputs nothing in Dotterel.

   To achieve the same result in Dotterel, `{^\\^}` is required. (stored in the JSON file as `"{^\\\\^}"`)

### Whitespaces

In Dotterel, other whitespace characters (tab, newlines) should also be wrapped in `{^...^}`, similar to how Plover's definition for the space character `S-P` is `{^ ^}`.

Example (all translations are in JSON format):

* The translation `" "` maps to nothing in both Plover and Dotterel.
* The translation `"\n"` maps to a newline in Plover, but maps to nothing in Dotterel.
* `"{^\n^}"` should be used instead, or `{#Return}` (which is not undoable)

### Numbers

Plover implicitly glues raw numbers while Dotterel treats them the same as other translations. Equivalent behaviour can be attained by explicitly using the glue operator, e.g. replace `1` with `{&1}`.

### Macros

Dotterel doesn't support Plover's `=<command>` macro syntax instead exclusively using the `{<command>}` syntax. Plover's `=undo` macro can be done with `{RETRO:UNDO}`.

### Undo

Dotterel requires an explicit undo dictionary entry. Typically this will be `"*": "{RETRO:UNDO}"`, which by default is found in `commands.json`, if you change or remove this dictionary, you'll need to add a similar entry.