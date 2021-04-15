Dotterel largely uses the same syntax and command names as Plover. This page lists Dotterel specific commands.

| Command | Action | Default stroke |
| --- | --- | --- |
| IME:EDITOR_ACTION | Typically performs the equivalent of the `Enter` key on a keyboard. Specific behaviour is determined by the active application. | `SKW-BGS` |
| IME:SWITCH_PREVIOUS | Switches to the previous (according to the list of input methods, not necessarily the previously selected input method) input method. | |
| IME:SWITCH_NEXT | Switches to the next input method. | |
| IME:SWITCH:_\<ID\>_ | Switches to a specific input method. For the _ID_ parameter see [Getting input method IDs](#getting-input-method-ids). | |
| IME:SHOW_PICKER | Shows the input method picker. | |

### Getting input method IDs

1. Install the application Automate. This application is capable of doing many things other than determining input method ID.
3. Create a new flow, and edit it.
4. Create an "Input method set" block, and tap at the block to edit it.
5. Tap the "Pick input method & subtype" button.
6. Choose an input method.
7. Click at the "fx" button at the right side of the "Input method" dialog, and copy the content (exclude the double quotes).
