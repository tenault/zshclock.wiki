This page details the various functions zshclock defines and uses.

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