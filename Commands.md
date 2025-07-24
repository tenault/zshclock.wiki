zshclock comes jam-packed with a bunch of commands for the ultimate experience in customization.

Below is a list of all available commands from the original peaclock, and the current status of their implementation. For backwards-compatibility, all peaclock commands are valid in zshclock, and always will be. zshclock provides its own commands on top of this, as shown by the `ztc` column.

Symbol | Meaning
:---: | ---
:x: | Not implemented yet
:o: | In progress
:white_circle: | Partially implemented
:white_check_mark: | Fully implemented

ztc | Status | Shortcut | Command | Arguments | Description
:---: | :---: | --- | --- | --- | ---
|| :white_circle: | `:` ||| Enter command bar
|| :white_circle: | `<ESC>` ||| Exit command bar, clear status
|| :white_circle: | `q`, `Q`, `<CTRL-C>` | `quit`, `exit` | | Exit zshclock
| :x: | :x: | `?`<sup>ztc</sup> | `help <search>` | `<search>: str` | View help screen, optionally by command
|| :x: || `mkconfig <file>` | `<file>: str` | Save current config to `<file>`
|| :x: || `mkconfig! <file>` | `<file>: str` | Overwrite and save current config to `<file>`
| :x: | :x: | `w` `e` `r` `t`<sup>ztc</sup> | `mode <value>` | `<value>: 'clock', 'timer', 'stopwatch', 'alarm (ztc only)'` | Change clock mode
|| :x: | `W` `E` `R` `T` `Y` | `view <value>` | `<value>: 'date', 'ascii', 'digital', 'binary', 'icon'` | Change display type
|| :x: | `<SPACE>` <br> `<BACKSPACE>` | `stopwatch <value>` | `<value>: 'clear', 'stop', 'start', '##h:##m:##s'` | Control the stopwatch, set initial time
|| :x: | `<SPACE>` <br> `<BACKSPACE>` | `timer <value>` | `<value>: 'clear', 'stop', 'start', '##h:##m:##s'` | Control the timer, set initial time
|| :x: || `rate-input <ms>` | `<ms>: integer` | How often to check for user input
|| :x: || `rate-refresh <ms>` | `<ms>: integer` | How often to refresh the entire clock
|| :x: || `rate-status <ms>` | `<ms>: integer` | How long to display status messages for
|| :x: || `locale <locale>` | `<locale>: str` | Set the locale, e.g. `en_US.utf8`
|| :x: || `timezone <zone>` | `<zone>: str` | Set the timezone, e.g. `America/Vancouver`
|| :x: || `date <format>` | `<format>: str` | Set the date format string
|| :x: || `fill <str>` | `<str>: str` | Set the character(s) to fill each clock block
|| :x: || `fill-active <str>` | `<str>: str` | Set the character(s) to fill each active clock block
|| :x: || `fill-inactive <str>` | `<str>: str` | Set the character(s) to fill each inactive clock block
|| :x: || `fill-colon <str>` | `<str>: str` | Set the character(s) to fill each colon block
|| :x: || `timer-exec <command>` | `<command>: str` | Command to run when timer goes off
|| :x: | `u` `i` `o` `p` <br> `x` `c` `v` <br> `b` `n` `m` <br> `,` `.` <br> `/` | `toggle <value>` | `<value>: 'ratio', 'margin', 'padding', 'block', 'active-fg', 'inactive-fg', 'colon-fg', 'active-bg', 'inactive-bg', 'colon-bg', 'background', 'date'` | Setting to adjust with `hjkl;'`
|| :x: || `block <x> <y>` | `<x>: integer` <br> `<y>: integer` | Clock block size
|| :x: || `block-x <size>` | `<size>: integer` | Clock block `x` size
|| :x: || `block-y <size>` | `<size>: integer` | Clock block `y` size
|| :x: || `padding <x> <y>` | `<x>: integer` <br> `<y>: integer` | Clock block padding size
|| :x: || `padding-x <size>` | `<size>: integer` | Clock block padding `x` size
|| :x: || `padding-y <size>` | `<size>: integer` | Clock block padding `y` size
|| :x: || `margin <x> <y>` | `<x>: integer` <br> `<y>: integer` | Clock margin size
|| :x: || `margin-x <size>` | `<size>: integer` | Clock margin `x` size
|| :x: || `margin-y <size>` | `<size>: integer` | Clock margin `y` size
|| :x: || `ratio <x> <y>` | `<x>: integer` <br> `<y>: integer` | Clock block ratio
|| :x: || `ratio-x <size>` | `<size>: integer` | Clock block ratio `x`
|| :x: || `ratio-y <size>` | `<size>: integer` | Clock block ratio `y`
|| :x: || `date-padding <size>` | `<size>: integer` | Space between clock face and date
|| :x: | `a` `s` `d` `f` `g` | `set <value> (on\|off)` | `<value>: 'hour-24', 'seconds', 'date', 'auto-size', 'auto-ratio'` | Switch setting on or off
|| :x: || `style <value> (#000-#fff\|#000000-#ffffff\|0-255\|<color>\|reverse\|clear)` | `<value>: 'active-fg', 'inactive-fg', 'colon-fg', 'active-bg', 'inactive-bg', 'colon-bg', 'background', 'date', 'text', 'prompt', 'success', 'error'` <br><br> `<color>: 'black [bright]', 'red [bright]', 'green [bright]', 'yellow [bright]', 'blue [bright]', 'magenta [bright]', 'cyan [bright]', 'white [bright]'` | Set color for element