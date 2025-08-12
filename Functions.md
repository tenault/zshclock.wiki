This page details the various functions zshclock defines and uses.

## Gizmos

<details>

<summary>Stash + Steal</summary>

### Hoarding

Because zsh does not permit multidimensional arrays, zshclock relies on the `stash` and `steal` functions to flatten, store, and retrieve arrays in the `ztc` dictionary. These functions are primarily used by components to store data later rendered by `paint`

ID | Usage | Description
:---: | :---: | :---
`ztcsth` | `ztc:stash <key> <array>` | <dl><dt>key</dt><dd>A unique key to later retrieve the stashed array</dd><dt>array</dt><dd>The array to stash</dd></dl>
`ztcstl` | `ztc:steal <key> <array>` | <dl><dt>key</dt><dd>The stashed array to retrieve</dd><dt>array</dt><dd>The array to overwrite with stashed data</dd></dl>

#### Example

```zsh
old_array=(one two @bthree@r four:ish five)
ztc:stash array old_array # ztc[array]="one@ntwo@n@@bthree@@r@nfour:ish@nfive"

new_array=()
ztc:steal array new_array # new_array=(one two @bthree@r four:ish five)
```

</details>