zshclock comes jam-packed with a bunch of commands for the ultimate experience in customization.

Below is a list of all available commands from the original peaclock, and the current status of their implementation. For backwards-compatibility, all peaclock commands are valid in zshclock, and always will be. zshclock provides its own commands on top of this, as shown by the `ztc` column.

| ztc | Status | Command | Arguments | Description |
| --- | ---: | --- | --- | --- |
| | :x: | `quit`, `exit` | | Exit zshclock |
| | :x: | `help <search>` | `<search>: str` | View help screen, optionally by command |
| | :x: | `mkconfig <file>` | `<file>: str` | Save current config to `<file>` |
| | :x: | `mkconfig! <file>` | `<file>: str` | Overwrite and save current config to `<file>` |
| | :x: | `mode <value>` | `<value>: 'clock', 'timer', 'stopwatch'` | Change clock mode |
| | :x: | `view <value>` | `<value>: 'date', 'ascii', 'digital', 'binary', 'icon'` | Change display type |
| | :x: | `stopwatch <value>` | `<value>: 'clear', 'stop', 'start', '##h:##m:##s'` | Control the stopwatch, set initial time |
| | :x: | `timer <value>` | `<value>: 'clear', 'stop', 'start', '##h:##m:##s'` | Control the timer, set initial time           |
| | :x: | `rate-input <ms>` | `<ms>: integer` | How often to check for user input |
| | :x: | `rate-refresh <ms>` | `<ms>: integer` | How often to refresh the entire clock |
| | :x: | `rate-status <ms>` | `<ms>: integer` | How long to display status messages for  |
| | :x: | `locale <locale>` | `<locale>: str` | Set the locale, e.g. `en_US.utf8` |
| | :x: | `timezone <zone>` | `<zone>: str` | Set the timezone, e.g. `America/Vancouver` |
| | :x: | `date <format>` | `<format>: str` | Set the date format string |
| | :x: | `fill <str>` | `<str>: str` | Set the character(s) to fill each clock block |
| | :x: | `fill-active <str>` | `<str>: str` | Set the character(s) to fill each active clock block |
| | :x: | `fill-inactive <str>` | `<str>: str` | Set the character(s) to fill each inactive clock block |
| | :x: | `fill-colon <str>` | `<str>: str` | Set the character(s) to fill each colon block |
| | :x: | `timer-exec <command>` | `<command>`: str | Command to run when timer goes off |
| | :x: | `toggle <value>` | `<value>: 'block', 'padding', 'margin', 'ratio', 'active-fg', 'inactive-fg', 'colon-fg', 'active-bg', 'inactive-bg', 'colon-bg', 'background', 'date'` | Setting to adjust with `hjkl;'` |
| | :x: | `block <x> <y>` | `<x>: integer`, `<y>: integer` | Clock block size |
| | :x: | `block <x> <y>` | `<x>: integer`, `<y>: integer` | Clock block size |
| | :x: | `block <x> <y>` | `<x>: integer`, `<y>: integer` | Clock block size |
| | :x: | `block <x> <y>` | `<x>: integer`, `<y>: integer` | Clock block size |
| | :x: | `block <x> <y>` | `<x>: integer`, `<y>: integer` | Clock block size |
| | :x: | `block <x> <y>` | `<x>: integer`, `<y>: integer` | Clock block size |
| | :x: | `block <x> <y>` | `<x>: integer`, `<y>: integer` | Clock block size |
| | :x: | `block <x> <y>` | `<x>: integer`, `<y>: integer` | Clock block size |
| | :x: | `block <x> <y>` | `<x>: integer`, `<y>: integer` | Clock block size |
| | :x: | `block <x> <y>` | `<x>: integer`, `<y>: integer` | Clock block size |
| | :x: | `block <x> <y>` | `<x>: integer`, `<y>: integer` | Clock block size |