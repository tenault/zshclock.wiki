When zshclock first starts up, it runs `ztc:plonk` to init all the config settings. Once done, it then runs `ztc:build` (which, you guessed it, builds the clock, rendering each component statically) and `ztc:drive` (which handles actually updating each component, as well as pretty much everything else)

At minimum, each component should register a `zc:order:<name>` function, and define five variables inside it:

- `ztc[<name>:h]` _(height)_
- `ztc[<name>:w]` _(width)_
- `ztc[<name>:y]` _(y-origin)_
- `ztc[<name>:x]` _(x-origin)_
- `ztc[<name>:data]`

The origin of each window is its top-left corner. Additionally, each component should also register a `ztc:alter:<name>` function which modifies `ztc[<name>:data]` every clock cycle. It's ___highly recommended___ to only store/retrieve component data with `ztc:stash` and `ztc:steal`, to ensure that flares are properly handled/escaped.

> [!NOTE]
> Your `ztc:order` function is what tells zshclock how big your component is, where it's located, and what's supposed to go inside it. The function can contain whatever you want, but should remain focused on the initial setup of your component, as it's only run when zshclock is first built, or whenever it resizes.
>
> Your `ztc:alter` function, on the other hand, runs every clock refresh. If you want your component to remain static and never change, you can set `ztc[<name>:static]=1` and skip defining this function. Alternatively, you can modify the height, width, and/or origin here to make your component move around. 

By convention, any other variables scoped locally inside the component should be prefixed with `_`, to help separate them from intentionally public variables.

### List of Configurables

All configurables take the form `ztc[<component>:<name>]`, where `<component>` is the name of your component, and `<name>` is the name of the configurable setting. Only the first five settings need to be declared by a component; all other settings are optional.

Name | Type | Description
--- | --- | ---
`h` | `Int` | Component height in lines
`w` | `Int` | Component width in cells
`y` | `Int` | Component y-origin
`x` | `Int` | Component x-origin
`data` | `String` | Component display data
| |
`overlay` | `Bool` | Controls whether this component floats above others or moves with them
`static` | `Bool` | Declares whether this component mutates on clock refreshes
| |
`data:format` | `String` | If set to `masked`, this allows data to be transformed/expanded according to `data:key` during paints.