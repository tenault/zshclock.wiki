Welcome to the zshclock wiki!

Whenever the milestone with custom components is met, this wiki will be updated to properly educate you peeps on how zshclock builds clock components. Until then, this page will be an unofficial sketchpad to jot down general structure, processes, and rules as the clock is evolved.

> [!TIP]
> Believe nothing you read here, and only half of what you see pushed to [`evolution`](https://github.com/tenault/zshclock/tree/evolution)

---

### Overview

zshclock renders the clock component-by-component. This allows different components to refresh and change data separately from each other. Currently, the clock renders components vertically, top-to-bottom. While each component can _technically_ overlap with one another, in practice none of the default ones do, thus each component reserves the full width of its claimed lines. There's no reason why this can't change in the future, it's just not something I've gotten around to yet.

### State Management

Internally, zshclock relies on a dictionary `zc` for state management. Ideally, `zc` would be multidimensional, but zsh gets crabby and disagreeable when attempting to process higher dimensions (as do I). Thus, a workaround is used: <ins>key splicing</ins>. Instead of calling `zc[key][subkey]`, zshclock uses `zc[key:subkey]`. You can think of this as namespacing variables to the component they're attached to.

```zsh
# component `foo` uses a variable `bar`
zc[foo:bar]="baz"
```

> [!IMPORTANT]
> One downside to this is that `zc` is unable to directly store other arrays. Trying to do so will result in a bad time. But just like with key splicing, we can take advantage of <ins>value splicing</ins>. zshclock provides two helper functions to assist with this: `zc_pack` and `zc_unpack`
>
> ```zsh
> array=(one two three)
> 
> zc_pack foo:bar array       # zc[foo:bar]="one:two:three"
> zc_unpack foo:bar new_array # new_array=(one two three)
> ```

With the following two exceptions, every variable stored in `zc` is namespaced to the component it belongs to.

- Global variables, ie. variables accessible to _all_ components, have no namespace. Currently, there are only three such variables:
    - `zc[vh]`: the viewport height
    - `zc[vw]`: the viewport width
    - `zc[components]`: a list of all active clock components
- Configuration variables, which are editable at runtime, are neither namespaced nor non-namespaced. Each one is prefixed with a `:`, as if the namespace was null:
    - `zc[:rate:input]`: the input refresh rate, default 50ms

When designing custom components, theres nothing stopping you from following your own format for variables and config options. There's also nothing stopping you from running `rm -rf /` on your work computer, but it's probably a bad idea. If you want to avoid potential name collisions, best to follow the conventions outlined above, hmm?

### Components

When zshclock first starts up, it runs `zc_plonk` to init all the config settings. Once done, it then runs `zc_build` (which, you guessed it, builds the clock, rendering each component statically) and `zc_drive` (which handles actually updating each component, as well as pretty much everything else)

To do this effectively, each component should: register a `zc_add_<name>` function, register four variables inside it (`zc[<name>:h]`, `zc[<name>:w]`, `zc[<name>:y]`, `zc[name:x]`), and finally call `zc_paint <name> ...` at the end.

By convention, any other variables scoped locally inside the component should be prefixed with an `_`, to help distinguish them from intentionally public variables.