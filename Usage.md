> [!NOTE]
> This entire wiki will be rewritten as part of the 1.0 release, with proper compartmentalization and awesome tutorials. Until then, this page will serve as a preliminary hub for zshclock usage.

For the tables below, a command marked with `ztc` indicates this feature/behavior is new with zshclock, and is not present/usable in the original peaclock.

---

### Shortcuts

When zshclock first starts up, all that's displayed is the default clockface (unless you've already setup a config file). Despite the lack of any visible input areas, there are several shortcuts you can use to quickly reconfigure the clock.

Shortcut | Description
--- | :---
`q` `Q` | Quit zshclock and returns to the terminal
`:` `<enter>` | Open the [command bar](#command-bar)
`<esc>` | Close the command bar <br> Clear status messages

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
`<up>` | Previous line in history
`<down>` | Next line in history
`<left>` | Move the cursor left
`<right>` | Move the cursor right
:x: `<tab>` | Autocomplete the command
`<alt-backspace>`<sup>ztc</sup> | Delete word
`<alt-up>`<sup>ztc</sup> | Previous line in history based on the current input
`<alt-down>`<sup>ztc</sup> | Next line in history based on the current input
`<alt-left>`<sup>ztc</sup> | Move the cursor one word left
`<alt-right>`<sup>ztc</sup> | Move the cursor one word right

> [!NOTE]
> On macOS, if the `<alt>` key is not working as expected, make sure your terminal is reading it correctly:
>
> - In the built-in Terminal, go to Settings 〉 Profiles 〉 Keyboard and make sure "Use Option as Meta" is checked.
> - In third-party terminals, this setting may reside in a config file.

<details>
<summary>Unix Terminal Shortcuts</summary>

<a name="shortcuts"></a>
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
`<ctrl-j>`<sup>ztc</sup> | Line feed/newline _(handled like `<enter>`)_
`<ctrl-k>`<sup>ztc</sup> | Forward delete from the cursor to the end
`<ctrl-l>`<sup>ztc</sup> | Clear screen _(empties the input)_
`<ctrl-m>`<sup>ztc</sup> | Submit the input <br> Open the command bar if closed <br> Close the command bar if empty | `<enter>`
`<ctrl-n>`<sup>ztc</sup> | Next line in history | `<down>`
`<ctrl-o>`<sup>ztc</sup> | Submit the input + display next line in history
`<ctrl-p>`<sup>ztc</sup> | Previous line in history | `<up>`
`<ctrl-q>`<sup>_disabled_</sup> | Literal insert
:x: `<ctrl-r>`<sup>ztc</sup> | Search backward in history
:x: `<ctrl-s>`<sup>ztc</sup> | Search forward in history
`<ctrl-t>`<sup>ztc</sup> | Swap two characters around the cursor
`<ctrl-u>` | Delete from the cursor to the beginning
`<ctrl-v>`<sup>_disabled_</sup> | Literal insert
`<ctrl-w>`<sup>ztc</sup> | Delete from the cursor to the beginning of current word | `<alt-backspace>`
`<ctrl-x>`<sup>ztc</sup> | Alternate the cursor between its current position and the beginning
`<ctrl-y>`<sup>ztc</sup> | Paste deleted text
:o: `<ctrl-z>`<sup>ztc</sup> | Suspend zshclock
|||
`<alt-b>`<sup>ztc</sup> | Move the cursor one word left | `<alt-left>`
`<alt-c>`<sup>ztc</sup> | Capitalize the current word
`<alt-d>`<sup>ztc</sup> | Forward delete from the cursor to the end of the current word
`<alt-f>`<sup>ztc</sup> | Move the cursor one word right | `<alt-right>`
`<alt-l>`<sup>ztc</sup> | Lowercase the current word
`<alt-n>`<sup>ztc</sup> | Next line in history based on the current input | `<alt-down>`
`<alt-p>`<sup>ztc</sup> | Previous line in history based on the current input | `<alt-up>`
`<alt-t>`<sup>ztc</sup> | Swap two words around the cursor
`<alt-u>`<sup>ztc</sup> | Uppercase the current word
`<alt-shift-,>`<sup>ztc</sup> | Retrieve the first line in history
`<alt-shift-.>`<sup>ztc</sup> | Retrieve the last line in history

_Shortcut behaviors follow the actions described in `man bash` as closely as possible_

</details>

#### Commands

All zshclock commands are case-insensitive, meaning you can quit zshclock with `:qUiT` if you're, like, some kind of psychopath.

Command | Description | Arguments
:---: | :--- | :---
`q`<sup>ztc</sup> `quit` `exit` | Quits zshclock and returns to the terminal
`date <format>` | Customizes the date line under the clock | <dl><dt>format</dt><dd>A string containing <a href="https://github.com/tenault/zshclock/wiki/Date-Formatting">strftime-compatible expansions</a> and <a href="https://github.com/tenault/zshclock/wiki/Flaring">flares</a></dd></dl>