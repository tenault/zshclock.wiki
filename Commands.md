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
|| :white_check_mark: | `<ESC>` ||| Exit command bar, clear status
|| :white_check_mark: | `q`, `Q`, `<CTRL-C>` | `quit`, `exit` | | Exit zshclock
| :o: | :o: | `?`<sup>ztc</sup> | `help <search>` | `str` | View usage, optionally by command
|| :x: || `mkconfig <file>` | `str` | Save current config to `<file>`
|| :x: || `mkconfig! <file>` | `str` | Overwrite and save current config to `<file>`
| :x: | :x: | `w` `e` `r` `t`<sup>ztc</sup> | `mode <value>` | `clock` `timer` `stopwatch` `alarm`<sup>ztc</sup> | Change clock mode
|| :x: | `W` `E` `R` `T` `Y` | `view <value>` | `date` `ascii` `digital` `binary` `icon` | Change display type
|| :x: | `<SPACE>` <br> `<BACKSPACE>` | `stopwatch <value>` | `clear` `stop` `start` `##h:##m:##s` | Control the stopwatch, set initial time
|| :x: | `<SPACE>` <br> `<BACKSPACE>` | `timer <value>` | `clear` `stop` `start` `##h:##m:##s` | Control the timer, set initial time
|| :x: || `rate-input <ms>` | `int` | How often to check for user input
|| :x: || `rate-refresh <ms>` | `int` | How often to refresh the entire clock
|| :x: || `rate-status <ms>` | `int` | How long to display status messages for
|| :x: || `locale <locale>` | `str` | Set the locale, e.g. `en_US.utf8`
|| :x: || `timezone <zone>` | `str` | Set the timezone, e.g. `America/Vancouver`
|| :o: || `date <format>` | `str` | Set the date format string
|| :x: || `fill <str>` | `str` | Set the character(s) to fill each clock block
|| :x: || `fill-active <str>` | `str` | Set the character(s) to fill each active clock block
|| :x: || `fill-inactive <str>` | `str` | Set the character(s) to fill each inactive clock block
|| :x: || `fill-colon <str>` | `str` | Set the character(s) to fill each colon block
|| :x: || `timer-exec <command>` | `str` | Command to run when timer goes off
|| :x: | `u` `i` `o` `p` <br> `x` `c` `v` <br> `b` `n` `m` <br> `,` `.` <br> `/` | `toggle <value>` | `ratio` `margin` `padding` `block` <br> `active-fg` `inactive-fg` `colon-fg` `active-bg` `inactive-bg` `colon-bg` `background` `date` | Setting to adjust with `hjkl;'`
|| :x: || `block <x> <y>` | _`<x>`_: `int` <br> _`<y>`_: `int` | Clock block size
|| :x: || `block-x <size>` | `int` | Clock block `x` size
|| :x: || `block-y <size>` | `int` | Clock block `y` size
|| :x: || `padding <x> <y>` | _`<x>`_: `int` <br> _`<y>`_: `int` | Clock block padding size
|| :x: || `padding-x <size>` | `int` | Clock block padding `x` size
|| :x: || `padding-y <size>` | `int` | Clock block padding `y` size
|| :x: || `margin <x> <y>` | _`<x>`_: `int` <br> _`<y>`_: `int` | Clock margin size
|| :x: || `margin-x <size>` | `int` | Clock margin `x` size
|| :x: || `margin-y <size>` | `int` | Clock margin `y` size
|| :x: || `ratio <x> <y>` | _`<x>`_: `int` <br> _`<y>`_: `int` | Clock block ratio
|| :x: || `ratio-x <size>` | `int` | Clock block ratio `x`
|| :x: || `ratio-y <size>` | `int` | Clock block ratio `y`
|| :x: || `date-padding <size>` | `int` | Space between clock face and date
|| :x: | `a` `s` `d` `f` `g` | `set <value> (on\|off)` | `hour-24` `seconds` `date` `auto-size` `auto-ratio` | Switch setting on or off
|| :x: || `style <value> (#000-#fff\|#000000-#ffffff\|0-255\|<color>\|reverse\|clear)` | _`<value>`_: `active-fg` `inactive-fg` `colon-fg` `active-bg` `inactive-bg` `colon-bg` `background` `date` `text` `prompt` `success` `error` <br><br> _`<color>`_: `black [bright]` `red [bright]` `green [bright]` `yellow [bright]` `blue [bright]` `magenta [bright]` `cyan [bright]` `white [bright]` | Set color for element