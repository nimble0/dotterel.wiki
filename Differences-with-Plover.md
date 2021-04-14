### Numbers

Plover implicitly glues raw numbers while Dotterel treats them the same as other translations. Equivalent behaviour can be attained by explicitly using the glue operator, e.g. replace `1` with `{&1}`.

### Macros

Dotterel doesn't support Plover's `=<command>` macro syntax instead exclusively using the `{<command>}` syntax. Plover's `=undo` macro can be done with `{RETRO:UNDO}`.

### Undo

Dotterel requires an explicit undo dictionary entry. Typically this will be `"*": "{RETRO:UNDO}"`, which by default is found in `commands.json`, if you change or remove this dictionary, you'll need to add a similar entry.