> [!NOTE]
> This entire wiki will be rewritten as part of the 1.0 release, with proper compartmentalization and awesome tutorials. Until then, this page will serve as a preliminary hub for zshclock usage.

### Shortcuts

When zshclock first starts up, all that's displayed is the default clockface (unless you've already setup a config file). Despite the lack of any visible input areas, there are several shortcuts you can use to quickly reconfigure the clock.

Shortcut | Description | Notes |
--- | :--- | :---
`q` `Q` `<CTRL-C>`* | Quits zshclock and returns to the terminal | _`<CTRL_C>` returns error code `1`_
`:` `<ENTER>`* | Opens the command bar (see below) | _If no command is typed, `<ENTER>` closes it again_
`<ESC>` | Closes the command bar <br> Clears status messages

### Command Bar

At the bottom of the clock is the command bar, where any and all settings can be adjusted on-the-fly. Whereas the shortcuts above provide for quick and easy clock adjustments, the command bar allows for the fine-tuning of any and every possible setting.

#### Interactions

Using the command bar is fairly straight-forward, and works how you'd expect.

Key | Description
--- | :---
`<ESC>` | Closes the command bar, cancelling the input <br> Clears status messages
`<ENTER>` | Submits the input, or closes the command bar if empty
`<BS>` `<CTRL-H>` | Deletes the character under the cursor
`<CTRL-U>` | Clears the input
`<LEFT>` `<CTRL-B>` | Move the cursor left
`<RIGHT>` `<CTRL-F>` | Move the cursor right

#### Commands

All zshclock commands are case-insensitive, meaning you can quit zshclock with `:qUiT` if you're, like, some kind of psychopath.

Command | Description
--- | :---
`q` `quit` `exit` | Quits zshclock and returns to the terminal