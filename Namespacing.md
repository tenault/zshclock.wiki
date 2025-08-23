Because zsh is my own worst nightmare come to life, it has basically no ability for file-scoped functions. In other words, all the different function names across all the source files must be unique from one another, or else collisions will just straight up be ignored.

The same goes for private variables. Technically, zsh provides `local` to try and restrict variables inside the function they're defined in, except that this completely falls apart for nested function calls (which is problem when your program is more or less _entirely_ comprised of nested function calls). So this means that _every goddamn private variable_ across _every goddamn file_ must also be unique from one another, including those stupid little throwaway variables inside `for` loops :skull:

Now, thankfully, variable collisions have been few and far in-between, and the naming workarounds have (in my opinion) greatly improved zshclock (there's a reason `ztc:stash` and `ztc:steal` use the variables `jewel` and `theft`). But it's at the point now where i'm running out of cool words in the thesaurus to use instead of `input` or `string`.

So therefore, zshclock is implementing a namespacing format. Does this make the code harder to read? Marginally. Does this mean the letters `ztc` are gonna be repeated excessively in each file, to the point where you question whether it's all just a massive marketing conspiracy? No comment.

It feels like a frustrating half-solution, but the only alternative is that each function and variable is a different dictionary word that only vaguely describes what it does, since the core collision problem isn't gonna magically go away. I'd rather have the code be more verbose than less, and at least this way functions can technically have the same names, at the cost of having to call something like `ztc:component:face:digital:order` instead of `digital:order`

It's a small price to pay. Each file defines its own functions, and since I can't think of a compelling reason why those functions would ever need to recursively call their siblings, I think it's safe to have each file get its own unique namespace and id, and have each function in that file share it.

For context, zshclock's source files are divided into several subfolders:

- `cassettes` for bundles of small, repeatable code
- `components` for clock components
- `engines` for core clock algorithms and pipelines
- `gizmos` for helper functions and zshclock-agnostic* code

<sup>_*agnostic in spirit only, as most algorithms are tailored for zshclock specifically._</sup>

The namespaces will come from the file paths and be part of the function names, and the IDs will be compressed versions of that (with some exceptions, such as assigning `z` for `core`, or `a` for components), and be attached to each variable.

For easy reference, I'm listing everything here:

ID | Namespace | Functions | File
:---: | :---: | :---: | :---
`ztcz` | `ztc:core:` | `build` `clean` `drive` `write` | [`core.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/core.zsh)
`ztcpl` | `ztc:plonk:` | `plonk` `commands` `components` `flares` | [`plonk.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/plonk.zsh)
`ztccc` | `ztc:cassette:commander:` | `clear` `enter` `leave` `serve` | [`cassettes/commander.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/cassettes/commander.zsh)
`ztccp` | `ztc:cassette:paint:` | `resize` `cycle` | [`cassettes/paint.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/cassettes/paint.zsh)
`ztcct` | `ztc:cassette:text:` | `shift` `yield` | [`cassettes/text.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/cassettes/text.zsh)
`ztcac` | `ztc:component:commander:` | `build` `cycle` | [`components/commander.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/components/commander.zsh)
`ztcad` | `ztc:component:date:` | `build` `cycle` | [`components/date.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/components/date.zsh)
`ztcafd` | `ztc:component:face:digital:` | `build` `cycle` | [`components/faces/digital.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/components/faces/digital.zsh)
`ztcpp` | `ztc:engine:paint:` | `paint` | [`engines/painter.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/engines/painter.zsh)
`ztcpd` | `ztc:engine:paint:` | `distill` | [`engines/paint/distill.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/engines/paint/distill.zsh)
`ztctf` | `ztc:engine:text:flare:` | `flare` `newline` `reset` `bold` `underline` `invert` | [`engines/text/flarer.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/engines/text/flarer.zsh)
`ztcti` | `ztc:engine:text:input:` | `input` | [`engines/text/input.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/engines/text/input.zsh)
`ztctp` | `ztc:engine:text:parse:` | `parse` `date` | [`engines/text/parser.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/engines/text/parser.zsh)
`ztcgz` | `ztc:gizmo:` | `stash` `steal` `weave` | [`gizmos/core.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/gizmos/core.zsh)
`ztcgt` | `ztc:gizmo:` | `words` `shift` | [`gizmos/text.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/gizmos/text.zsh)