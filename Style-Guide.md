zshclock uses the following style guide for code formatting.

## Preamble Ramble

> "What? A style guide? Are you _insane_?"

Look, I get it. Code should be about code, and code presentation really shouldn't matter all that much.

Except that, when code is presented cleanly, it's not only easier to comprehend and debug, but also easier to organize and split into separate files as the codebase grows. Clean code runs just as fast as messy code, with the only downside being (marginally) larger file sizes. In the era of infinite digital storage, this is a non-issue. In the worst case, clean code can always be minified, but it's a lot harder to go back the other way.

> [!IMPORTANT]
> zshclock code contributions are expected to adhere to this guide. You don't have to like it, you don't have to make it your new standard for every project you work on, but you do have to follow it if you want to add your code to zshclock.

With that being said, if you have a question or concern regarding anything in this guide (or zshclock in general), please don't hesitate to bring it up. Nothing in this guide is set in stone; after all, zshclock is open source for a reason, and feedback and discussions (no matter how big or small) benefit everyone.

## Style Guide

Your code must be readable. If you retain nothing else from this guide, retain this. Above all, code should _always_ prioritize readability, even if that means sacrificing one of these formatting rules.

Readability is hard to concretely define. What makes something "readable" varies from person to person, language to language, and skill level to skill level. In general, readable code should flow like a natural language. Be thoughtful, but more importantly, be consistent. If you opt to write something one way, then commit to it and write it that way every time.

If you think something might be hard to parse, then it probably is. Readable code should be easy to break into logical parts. That doesn't mean you have to scrutinize every line to make sure a beginner could follow it, but don't be the jackass so obsessed with one-line code they accidentally create the next Kryptos monument. Code naturally wants to organize itself, so don't get in its way.

> [!NOTE]
> Ternary statements _are_ allowed, but try to use them sparingly.

Every rule in this guide is designed to help maximize readability. Use your best judgement, and don't overthink it.

---

### 1. Use comments and empty space

> If your code is clean and readable, then you shouldn't need to comment it; the code should describe itself.

This is a nice ideal to strive for, but the reality is that sometimes, code just kinda sucks sometimes. There's no shame in commenting your code. At a minimum, use comments and empty lines to break parts into logical sections, and explain complicated algorithms and dense/vague statements.

zshclock follows a unique format for code organization, akin to html headings. Using unicode symbols, different types of headings are used to group and organize the codebase together, intentionally designed to be easy to identify when scrolling. View `zshclock.zsh` for examples of usage.

```zsh
# ┌───────────────────────────────────────┐
# │ ░░▒▒▓▓██  TOP-LEVEL HEADING  ██▓▓▒▒░░ │
# └───────────────────────────────────────┘

# Logically groups functions/top-level statements and labels major sections.
```
```zsh
# ┌───────────────┐
# │    heading    │
# └───────────────┘

# Groups functions/objects together within a top-level section.
```
```zsh
# ┌╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴┐
# ╎    subheading    ╎
# └╶╶╶╶╶╶╶╶╶╶╶╶╶╶╶╶╶╶┘

# Sub-groups functions/objects together under a heading.
```
```zsh
# ───── minor heading ─────

# Groups statements/labels sections within classes and functions
```
```zsh
# ╶╶╶╶╶ minor subheading ╴╴╴╴╴

# Sub-groups statements/labels sections within loops/nested blocks
```

When contributing code, do you best to place your additions within an already-existing section, or create new ones as needed. Avoid overusing headings.

---

### 2. Minimize gibberish

Unsurprisingly, zshclock is written in zsh, a language so horrifically unbothered by readability that at times it almost feels intentional in its efforts to make you craft gibberish (looking at you, parameter expansions). The gibberish is unavoidable, so work the rest of your code around it. Break gibberish and dense expressions into multiple parts whenever you can, and don't be afraid to use extra variables.

:white_check_mark: __Do__
```zsh
local _input=(${(As: :)1})
local _command=${(L)_input[1]//\\/\\\\}

local _commands
ztc:steal :commands _commands

if (( _commands[(Ie)$_command] )); then
    ztc:parse:$_command ${_input:1}
    ztc:commander:leave
fi
```

:x: __Don't__
```zsh
local _commands
ztc:steal :commands _commands

if (( _commands[(Ie)${(L)${(As: :)1}[1]//\\/\\\\}] )); then
    ztc:parse:${(L)${(As: :)1}[1]//\\/\\\\} ${${(As: :)1}:1}
    ztc:commander:leave
fi
```

---

### 3. Namespace variables

zshclock namespaces all its variables with `ztc:`. Technically, there's nothing stopping you from naming your variables whatever you want, but in an effort to avoid collisions with other programs, you should really namespace them.

:white_check_mark: Do
```zsh
ztc:foo="bar"
```

:x: Don't
```zsh
foo="bar"
```

> [!NOTE]
> Colons (`:`) are used to organize namespaces instead of underscores (`_`) because reasons.

If you're writing a custom component, add your component's name to the namespacing.

:white_check_mark: Do
```zsh
ztc:custom:foo="bar"
```

:x: Don't
```zsh
ztc:custom_foo="bar"
```

---

### 4. Avoid acronyms and abbreviations

> Writing code is slow and boring. Why type many letter when few letter do trick?

As always, code should prioritize readability. Take the two seconds to write out the full name. Your future self will thank you.

:white_check_mark: __Do__
```zsh
ztc[:date]="%a %b %d %p"
ztc[:rate:input]=50
ztc[:rate:refresh]=1000
ztc[:rate:status]=5000

local _commands=(date)
ztc:stash :commands _commands
```

:x: __Don't__
```zsh
z[:d]="%a %b %d %p"
z[:r:i]=50
z[:r:r]=1000
z[:r:s]=5000

local _c=(date)
z:st :c _c
```

---

### 5. Make use of whitespace

Writing one-line code feels great! Reading one-line code feels not-so-great. Not every statement has to stretch multiple lines (for example, zshclock usually collapses simple if statements for brevity), but limit your code collapses and long lines to simple statements only.

Do not collapse more than two consecutive statements onto the same line. Utilize empty lines to naturally group sections together. Always nest, keep your nesting consistent, and keep your indents at 4 spaces (8 makes your code feel separated, and 2 doesn't seperate it enough, especially when scrolling or viewing quickly at a glance).

:white_check_mark: __Do__
```zsh
local _weaved=()

for _i in {1..$_length}; do
    local _select=()

    for _item in $_array; do
        local _sub=(${(As:@:)_item})
        _select+=($_sub[$_i])
    done

    _weaved+=(${(j:@:)_select})
done
```

:x: __Don't__
```zsh
local _weaved=()
for _i in {1..$_length}; do
    local _select=()
    for _item in $_array; do
        local _sub=(${(As:@:)_item})
        _select+=($_sub[$_i])
    done
    _weaved+=(${(j:@:)_select})
done
```
```zsh
local _weaved=(); for _i in {1..$_length}; do
  local _select=()
    for _item in $_array; do
      local _sub=(${(As:@:)_item})
              _select+=($_sub[$_i])
    done
  _weaved+=(${(j:@:)_select})
done
```
```zsh
local _w=(); for _i in {1..$_l}; do local _s; for _e in $_a; do local _b=(${(As:@:)_e}); _s+=($_b[$_i]); done; _w+=(${(j:@:)_s}); done
```

---

### 6. Make use of whitespace (contd.)

Case statements can be formatted in several ways, depending on how dense they are. In general, try to collapse your statements as much as possible. If each case can fit on a signle line, squish all cases to reflect that. If one case breaks across multiple lines, _all_ cases must sit across multiple lines, even if those cases consist of only a single line. Do not mix squished and non-squished cases in a single statement.

Normally, if a case breaks across multiple lines, the terminator `;;` sits on its own line. However, if the entire case is wrapped in an `if` or `for`/`while` block, then it's acceptable to attach the terminator to the completion command (`fi`, `done`, `esac`). This exception does _not_ apply if the case contains other lines outside the `if`/`for`/`while` block

:white_check_mark: __Do__
```zsh
case $_character in
    (0) _mask=(111 101 101 101 111) ;;
    (1) _mask=(001 001 001 001 001) ;;
    (2) _mask=(111 001 111 100 111) ;;
    (3) _mask=(111 001 111 001 111) ;;
    (4) _mask=(101 101 111 001 001) ;;
    (5) _mask=(111 100 111 001 111) ;;
    (6) _mask=(111 100 111 101 111) ;;
    (7) _mask=(111 001 001 001 001) ;;
    (8) _mask=(111 101 111 101 111) ;;
    (9) _mask=(111 101 111 001 111) ;;
    (:) _mask=( 0   1   0   1   0 ) ;;
esac
```
:white_check_mark: __Do__
```zsh
case $_command in
    (q|quit|exit)
        ztc:clean
        ;;
    (*)
        if (( _commands[(Ie)$_command] )); then
            ztc:parse:$_command ${_input:1}
            ztc:commander:leave
        fi ;;
esac
```
:x: __Don't__
```zsh
case $_character in
    (0)
        _mask=(111 101 101 101 111)
        ;;
    (1)
        _mask=(001 001 001 001 001)
        ;;
    (2)
        _mask=(111 001 111 100 111)
        ;;

    # ╶╶╶╶╶ etc... ╴╴╴╴╴

    (:)
        _mask=( 0   1   0   1   0 )
        ;;
esac
```
:x: __Don't__
```zsh
case $_character in
    (0) _mask=(111 101 101 101 111)
        ;;
    (1) _mask=(001 001 001 001 001) ;;
    (2)
        _mask=(111 001 111 100 111)
        ;;
    # ╶╶╶╶╶ etc... ╴╴╴╴╴

    (:)
        _mask=( 0   1   0   1   0 ) ;;
esac
```
:x: __Don't__
```zsh
case $_command in
    (q|quit|exit) ztc:clean ;;
    (*)
        if (( _commands[(Ie)$_command] )); then
            ztc:parse:$_command ${_input:1}
            ztc:commander:leave
        fi ;;
esac
```
:x: __Don't__
```zsh
case $_command in
    (q|quit|exit)
        ztc:clean
        ;;
    (*)
        if (( _commands[(Ie)$_command] )); then
            ztc:parse:$_command ${_input:1}
            ztc:commander:leave
        fi
        ;; # <-- this should sit with `fi` above
esac
```
:x: __Don't__
```zsh
($'\x17')
    local _erase=${(*)${_input:0:_index}/%[[:space:]]#} # trim trailing spaces
    local _trim=${(MS)_erase##[[:graph:]]*[[:graph:]]}  # trim all whitespace

    if [[ -z $_trim ]]; then _trim=${(MS)_erase##[[:graph:]]}; fi

    if [[ ! $_erase =~ ' ' ]]; then _erase=''
    else _erase="${_erase%[[:space:]]*} "; fi ;;  # <-- here, the terminator should be on its own line
```

If a case statement contains minor subheadings to help organize the code, then the formatting for each case should be considered individually:

:white_check_mark: __Do__
```zsh
case $_key in

    # ╶╶╶╶╶ <ctrl-a> (move cursor to beginning) ╴╴╴╴╴

    ($'\x1') ztc[commander:cursor]=${#_input} ;;

    # ╶╶╶╶╶ <ctrl-b> (<left>) ╴╴╴╴╴

    ($'\x2') if (( _index > 0 )); then (( ztc[commander:cursor]++ )); fi ;;

    # ╶╶╶╶╶ <ctrl-d> (forward delete) ╴╴╴╴╴

    ($'\x4')
        if (( ${#_input} == 0 )); then ztc:commander:leave
        else
            if (( _index != ${#_input} )); then
                ztc[commander:input]=${_input:0:_index}${_input:$(( _index + 1 ))}
                (( ztc[commander:cursor]-- ))
            fi
        fi ;;

esac
```
:x: __Don't__
```zsh
case $_key in

    # ╶╶╶╶╶ <ctrl-a> (move cursor to beginning) ╴╴╴╴╴

    ($'\x1')
        ztc[commander:cursor]=${#_input}
        ;;

    # ╶╶╶╶╶ <ctrl-b> (<left>) ╴╴╴╴╴

    ($'\x2')
        if (( _index > 0 )); then (( ztc[commander:cursor]++ )); fi
        ;;

    # ╶╶╶╶╶ <ctrl-d> (forward delete) ╴╴╴╴╴

    ($'\x4')
        if (( ${#_input} == 0 )); then ztc:commander:leave
        else
            if (( _index != ${#_input} )); then
                ztc[commander:input]=${_input:0:_index}${_input:$(( _index + 1 ))}
                (( ztc[commander:cursor]-- ))
            fi
        fi ;;

esac
```

---

### 7. Limit core functions to five-letters

This is the _only_ rule that actually contributes nothing to the codebase, and likely ruins readability, but the precedent was established and it won't be broken now. Every core function (`ztc:<function_name>`) is limited to a five-letter name, for literally no reason. Consider it a fun linguistic challenge. Examples include `ztc:write`, `ztc:alter`, `ztc:drive`, etc.

In practice, you can most likely forget this rule exists. Component code (or anything else outside of the core functions) is not limited by this restriction, and the code you contribute will almost certainly not add a brand-new core function. But in the rare case you do exactly that, then keep the pattern going and give it a neat five-letter name.