Welcome to the zshclock wiki!

Whenever the milestone with custom components is met, this wiki will be updated to properly educate you peeps on how zshclock builds clock components. Until then, this page will be an unofficial reference to jot down general structure, processes, and rules as the clock is evolved.

> [!TIP]
> Believe nothing you read here, and only half of what you see pushed to [`evolution`](https://github.com/tenault/zshclock/tree/evolution)

---

### Overview

zshclock renders the clock component-by-component. This allows different components to refresh and change data separately from each other. Currently, the clock renders components vertically, top-to-bottom. While each component can _technically_ overlap with one another, in practice none of the default ones do, thus each component reserves the full width of its claimed lines. There's no reason why this can't change in the future, it's just not something I've gotten around to yet.

### State Management

Internally, zshclock relies on a dictionary `ztc` for state management. Ideally, `ztc` would be multidimensional, but zsh gets crabby and disagreeable when attempting to process higher dimensions (as do I). Thus, a workaround is used: <ins>key splicing</ins>. Instead of calling `ztc[key][subkey]`, zshclock uses `ztc[key:subkey]`. You can think of this as namespacing variables to the component they're attached to.

```zsh
# component `foo` uses a variable `bar`
ztc[foo:bar]="baz"
```

> [!IMPORTANT]
> One downside to this is that `ztc` is unable to directly store other arrays. Trying to do so will result in a bad time. But just like with key splicing, we can take advantage of <ins>value splicing</ins>. zshclock provides two helper functions to assist with this: `ztc:stash` and `ztc:steal`
>
> ```zsh
> array=(one two three:four)
> 
> ztc:stash foo:bar array       # ztc[foo:bar]="one@two@three:four"
> ztc:steal foo:bar new_array # new_array=(one two three:four)
> ```

With the following two exceptions, every variable stored in `zc` is namespaced to the component it belongs to.

- Global variables, ie. variables accessible to _all_ components, have no namespace. Currently, there are only three such variables:
    - `ztc[vh]`: the viewport height
    - `ztc[vw]`: the viewport width
    - `ztc[components]`: a list of all active clock components
- Configuration variables, which are editable at runtime, are neither namespaced nor non-namespaced. Each one is prefixed with `:`, as if the namespace was null:
    ```zsh  
    ztc[:rate:input]=50 # input timeout, default 50ms
    ```

When designing custom components, there's nothing stopping you from following your own format for variables and config options. There's also nothing stopping you from running `rm -rf /` on your work computer, but it's probably a bad idea. If you want to avoid potential name collisions and keep you clock running nice and smooth, best to follow the conventions outlined above, hmm?

### Components

When zshclock first starts up, it runs `ztc:plonk` to init all the config settings. Once done, it then runs `ztc:build` (which, you guessed it, builds the clock, rendering each component statically) and `ztc:drive` (which handles actually updating each component, as well as pretty much everything else)

At minimum, each component should register a `zc:order:<name>` function, and define five variables inside it:

- `ztc[<name>:h]` _(height)_
- `ztc[<name>:w]` _(width)_
- `ztc[<name>:y]` _(y-origin)_
- `ztc[<name>:x]` _(x-origin)_
- `ztc[<name>:data]`

The origin of each window is its top-left corner. Additionally, each component should also register a `ztc:alter:<name>` function which modifies `ztc[<name>:data]` every clock cycle.

> [!NOTE]
> Your `ztc:order` function is what tells zshclock how big your component is, where it's located, and what's supposed to go inside it. The function can contain whatever you want, but should remain focused on the initial setup of your component, as it's only run when zshclock is first built, or whenever it resizes.
>
> Your `ztc:alter` function, on the other hand, runs every clock refresh. If you want your component to remain static and never change, you can set `ztc[<name>:static]=1` and skip defining this function. Alternatively, you can modify the height, width, and/or origin here to make your component move around. 

By convention, any other variables scoped locally inside the component should be prefixed with `_`, to help separate them from intentionally public variables.

### Paint

`ztc:paint` is the core engine driving every screen refresh. It is responsible for iterating over every component (or specific components if given), collecting their data, and reformatting it for display. It transforms the data with ANSI escape sequences and creates a single string for `ztc:write` to render.

It currently operates in two modes: `default` and `masked`, set by `ztc[<name>:data:format]`. In `default` mode, data is displayed as-is, formatting only color/position codes. In `masked` mode, the data is assumed to be masked with single characters, and transforms each occurence with a defined replacement (`0 -> 'OFF'`, `1 -> 'ON'`, etc).

In either mode, the data is assumed to be in the format `line@line@line...`. Excluding position codes, each line is assumed to be complete, and `ztc:paint` renders these lines from top to bottom, truncating to fit with the window dimensions. In other words, once a line is painted, it will not be returned to, so each component must handle all the necessary processing to ensure lines are displayed correctly.

> [!TIP]
> When formatting data in components, it's often easier (and more efficient) to process each character one at a time, rather than line-by-line. If you can create an array where each element represents a full character, then you can use `ztc:weave <array_name>` to automatically format it the way `ztc:paint` requires:
>
> ```zsh
> _staged=(a1@a2@a3@a4@a5 b1@b2@b3@b4@b5 c1@c2@c3@c4@c5)
>
> ztc:weave _staged # (a1@b1@c1 a2@b2@c2 a3@b3@c3 a4@b4@c4 a5@b5@c5)
> ```

zshclock components can optionally set their `h`, `w`, `y`, and `x` parameters to `:auto`, which allows `ztc:paint` to calculate those values based on component data. This enables things like automatic centering and correct positioning relative to other components.

Optionally, a component can declare `ztc[<name>:overlay]=1` to explicitly state the component should sit separate from the clock itself.