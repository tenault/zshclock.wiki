Components are self-contained clock parts. They control what a part looks like, where it goes, and what it does.

Each component defines two functions: `build` and `cycle`. `build` is called once when the clock is first built (and whenever it resizes), and it's where a component's properties are declared (position, size, data format, etc). `cycle` is called on every clock cycle, and controls how the component data changes each cycle.

The following is a list of built-in properties for components to use. At minimum, a component must define `position` and `data`.

Property | Explanation
:---: | :---
`pos` | Shorthand array to define `(y x h w)`, in that order.<br>Also permits:<ul><li><code>(a b c) # -> x y h&w</code></li><li><code>(a b)   # -> x&y h&w</code></li><li><code>(a)     # -> x&y&h&w</code></li></ul>If `auto` is used, then `h` and `w` are calculated based on `data`, and `x` and `y` are based on `margin:auto`</li></ul>
`x` | The x-origin of the component's top-left corner.
`y` | The y-origin of the component's top-left corner.
`w` | The width of the component.
`h` | The height of the compoment.
`margin` | Shorthand array to define `(margin:top margin:right margin:bottom margin:left)`, in that order<br>Also permits:<ul><li><code>(a b c) # -> margin:top margin:sides margin:bottom</code></li><li><code>(a b)   # -> margin:vertical margin:horizontal</code></li><li><code>(a)     # -> margin:all</code></li></ul>If `auto` is used, the margin is calculated to center the component in the middle of the viewport based on `h` and `w` from `pos`, or else is set to `0` if `x`/`y` are set to anything besides `auto`
`margin:left` | The left margin.
`margin:right` | The right margin.
`margin:top` | The top margin.
`margin:bottom` | The bottom margin.
`padding` | Shorthand array to define `(padding:top padding:right padding:bottom padding:left)`, in that order<br>Also permits:<ul><li><code>(a b c) # -> padding:top padding:sides padding:bottom</code></li><li><code>(a b)   # -> padding:vertical padding:horizontal</code></li><li><code>(a)     # -> padding:all</code></li></ul>
`padding:left` | The left padding.
`padding:right` | The right padding.
`padding:top` | The top padding.
`padding:bottom` | The bottom padding.
`data` | The data (component text) to display.
`data:format` | The data format, such as `masked`, allowing for alternative rendering methods.


