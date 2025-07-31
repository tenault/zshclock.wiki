> [!NOTE]
> This entire wiki will be rewritten as part of the 1.0 release, with proper compartmentalization and awesome tutorials. Until then, this page will serve as a preliminary hub for zshclock usage.

For the tables below, a command marked with `ztc` indicates this feature/behavior is new with zshclock, and is not present/usable in the original peaclock.

---

### Shortcuts

When zshclock first starts up, all that's displayed is the default clockface (unless you've already setup a config file). Despite the lack of any visible input areas, there are several shortcuts you can use to quickly reconfigure the clock.

Shortcut | Description | Notes |
--- | :--- | :---
`q` `Q` | Quits zshclock and returns to the terminal
`:` `<enter>` | Opens the [command bar](#command-bar) | _If no command is typed, `<ENTER>` closes it again_
`<esc>` | Closes the command bar <br> Clears status messages

---

### Command Bar

At the bottom of the clock is the command bar, where any and all settings can be adjusted on-the-fly. Whereas the shortcuts above provide for quick and easy clock adjustments, the command bar allows for the fine-tuning of any and every possible setting.

#### Interactions

Using the command bar is fairly straight-forward, and works how you'd expect.

Key | Description
--- | :---
`<esc>` | Close the command bar <br> Clear status messages<sup>ztc</sup>
`<enter>` | Submit the input <br> Open the command bar if closed<sup>ztc</sup> <br> Close the command bar if empty<sup>ztc</sup>
`<backspace>` | Delete the character under the cursor
:x: `<up>` | Previous line in history
:x: `<down>` | Next line in history
`<left>` | Move the cursor left
`<right>` | Move the cursor right
:x: `<tab>` | Autocomplete the command

#### Terminal Shortcuts

The command bar also fully supports unix terminal shortcuts:

Key | Description | Alias
--- | :--- | :---
`<ctrl-a>` | Move the cursor to the beginning
`<ctrl-b>` | Move the cursor left | `<left>`
`<ctrl-c>` | Force-quit zshclock with status code `1`
`<ctrl-d>` | Forward delete the character above the cursor <br> Close the command bar if empty<sup>ztc</sup>
`<ctrl-e>` | Move the cursor to the end
`<ctrl-f>` | Move the cursor right | `<right>`
`<ctrl-g>`<sup>ztc</sup> | Abort the input | `<esc>`
`<ctrl-h>` | Delete the character under the cursor | `<backspace>`
:x: `<ctrl-i>`<sup>ztc</sup> | Autocomplete the command | `<tab>`
`<ctrl-j>`<sup>ztc</sup> | Line feed/newline | Handled like `<enter>`
`<ctrl-k>`<sup>ztc</sup> | Forward delete from the cursor to the end
`<ctrl-l>`<sup>ztc</sup> | Clear the input _(saving in history)_
`<ctrl-m>`<sup>ztc</sup> | Submit the input <br> Open the command bar if closed <br> Close the command bar if empty | `<enter>`
:x: `<ctrl-n>`<sup>ztc</sup> | Next line in history | `<down>`
:x: `<ctrl-o>`<sup>ztc</sup> | Submit the input + display next line in history
:x: `<ctrl-p>`<sup>ztc</sup> | Previous line in history | `<up>`
:x: `<ctrl-q>`<sup>ztc</sup> | Pause clock output
:x: `<ctrl-r>`<sup>ztc</sup> | Display/search command history
:x: `<ctrl-s>`<sup>ztc</sup> | Resume clock output
`<ctrl-t>`<sup>ztc</sup> | Swap the two characters around the cursor
`<ctrl-u>` | Delete from the cursor to the beginning
`<ctrl-v>`<sup>_disabled_</sup> | Literal insert
:o: `<ctrl-w>`<sup>ztc</sup> | Delete from the cursor to the beginning of the word
:x: `<ctrl-x>`<sup>ztc</sup> | Alternate between the cursor and the beginning
`<ctrl-y>`<sup>ztc</sup> | Paste deleted text
:o: `<ctrl-z>`<sup>ztc</sup> | Suspend the clock

#### Commands

All zshclock commands are case-insensitive, meaning you can quit zshclock with `:qUiT` if you're, like, some kind of psychopath.

Command | Description
--- | :---
`q`<sup>ztc</sup> `quit` `exit` | Quits zshclock and returns to the terminal