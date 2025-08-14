This page lists the various functions zshclock defines and uses.

## Components

Components are the core of zshclock. Each one creates and operates a specific clock part, defining what it looks like, how it works, and where it goes.

The following is a list of built-in components that ship with zshclock, but custom ones can be added too. Each component implements `order` and `alter`, which initializes various settings and updates the component each refresh respectively. For completeness, these functions are listed here, but each one takes no arguments, and none are intended to be called directly.

<details>
<summary>Commander</summary>

### Commander

This component controls the command bar.

ID | Usage
:---: | :---:
`ztcoc` | `ztc:component:order:commander`
`ztcac` | `ztc:component:alter:commander`

<sup>_Source: [`cradle/components/commander.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/components/commander.zsh)_</sup>

</details>

<details>
<summary>Date</summary>

### Date

This component controls the date line underneath the clock face.

ID | Usage
:---: | :---:
`ztcod` | `ztc:component:order:date`
`ztcad` | `ztc:component:alter:date`

<sup>_Source: [`cradle/components/date.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/components/date.zsh)_</sup>

</details>

<details>
<summary>Digital</summary>

### Digital

This component implements the digital clock face.

ID | Usage
:---: | :---:
`ztcofd` | `ztc:component:order:face:digital`
`ztcafd` | `ztc:component:alter:face:digital`

<sup>_Source: [`cradle/components/faces/digital.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/components/faces/digital.zsh)_</sup>

</details>

## Gizmos

Gizmos are auxiliary functions that extend zsh with new behaviors and capabilities. While primarily written for zshclock, the algorithms running inside each function are fairly general and could aid other zsh programs too.

<details>
<summary>Hoarder</summary>

### Hoarder

Because zsh does not permit multidimensional arrays, zshclock relies on the `stash` and `steal` functions to flatten, store, and retrieve arrays in the `ztc` dictionary. These functions are primarily used by components to store data later rendered by `paint`

ID | Usage | Description
:---: | :---: | :---
`ztcsth` | `ztc:gizmo:stash <key> <array>` | <dl><dt>key</dt><dd>A unique key to later retrieve the stashed array</dd><dt>array</dt><dd>The array to stash</dd></dl>
`ztcstl` | `ztc:gizmo:steal <key> <array>` | <dl><dt>key</dt><dd>The stashed array to retrieve</dd><dt>array</dt><dd>The array to overwrite with stashed data</dd></dl>

<sup>_Source: [`cradle/gizmos/hoarder.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/gizmos/hoarder.zsh)_</sup>

#### Example Usage

```zsh
old_array=(one two @bthree@r four:ish five)
ztc:gizmo:stash array old_array # ztc[array]="one@ntwo@n@@bthree@@r@nfour:ish@nfive"

new_array=()
ztc:gizmo:steal array new_array # new_array=(one two @bthree@r four:ish five)
```

</details>

<details>
<summary>Poet</summary>

### Poet

When processing text, it's useful to know the indices of the closest word boundaries, and transform the text at those boundaries. `words` and `shift` work cooperatively to achieve this.

__NOTE:__ These functions are used exclusively to implement unix shortcuts, and are _not_ intended for general use.

ID | Usage | Description
:---: | :---: | :---
`ztcwd` | `ztc:gizmo:words <string> <cursor> <selector>` | <dl><dt>string</dt><dd>The string to operate on</dd><dt>cursor</dt><dd>The current index of the cursor in the string</dd><dt>selector</dt><dd>Can be <code>left</code>, <code>right</code>, or <code>both</code>, and is followed by 2 (or 4 if <code>both</code>) variable names to store: <ul><li>the left half of the string before the closest left word boundary</li><li>the right half of the string after the closest right word boundary,</li><li>the substring from the closest left word boundary to the cursor</li><li>the substring from the cursor to the closest right word boundary</li></ul></dd></dl>
`ztcws` | `ztc:gizmo:shift <string> <cursor> <transform> <left> <right> <left_word> <right_word>` | <dl><dt>string</dt><dd>The string to operate on</dd><dt>cursor</dt><dd>The current index of the cursor in the string</dd><dt>transform</dt><dd>The operation to perform. Can be one of: <ul><li><code>T</code> for transpose</li><li><code>C</code> for capitalize</li><li><code>L</code> for lowercase</li><li><code>U</code> for uppercase</li></ul></dd><dt>left</dt><dd>The left half of the string before the closest left word boundary, obtained from `words`</dd><dt>right</dt><dd>The right half of the string after the closest right word boundary, obtained from `words`</dd><dt>left_word</dt><dd>The substring from the closest left word boundary to the cursor, obtained from `words`</dd><dt>right_word</dt><dd>The substring from the cursor to the closest right word boundary, obtained from `words`</dd></dl>

<sup>_Source: [`cradle/gizmos/poet.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/gizmos/poet.zsh)_</sup>

#### Example Usage

```zsh
# ───── words ─────

string="the foo bars at midnight"
cursor=9 # between 'b' and 'a' in 'bars'

ztc:gizmo:words string cursor left left_half left_word
# left_half="the foo"
# left_word="b"

cursor=8 # before 'b' in 'bars'
ztc:gizmo:words string cursor both left_half right_half left_word right_word
# left_half="the"
# left_word="foo"
# right_word="bars"
# right_half="at midnight"


# ───── shift ─────

ztc:gizmo:shift string cursor U left_half right_half left_word right_word
# string="the foo BARS at midnight"

```

</details>

<details>
<summary>Weaver</summary>

### Weaver

`paint` renders each component line-by-line, top-to-bottom. However, especially when processing text for font rendering, it's much more useful for each component to process all the lines for each character iteratively, resulting in a mixed-up array. `weave` reassembles this array back into the structure `paint` requires.

ID | Usage | Description
:---: | :---: | :---
`ztcwv` | `ztc:gizmo:weave <array>` | <dl><dt>array</dt><dd>The array to weave.</dd></dl>

<sup>_Source: [`cradle/gizmos/weaver.zsh`](https://github.com/tenault/zshclock/blob/main/cradle/gizmos/weaver.zsh)_</sup>

#### Example Usage

```zsh
array=(one@none@none two@ntwo@ntwo three@nthree@nthree)
ztc:gizmo:weave array # array=(one@ntwo@nthree one@ntwo@nthree one@ntwo@nthree)
```

</details>