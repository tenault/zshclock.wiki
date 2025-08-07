zshclock uses a special syntax for text formatting, similar to escape codes like `\n` or `\e`.

### Examples

Let's say you have some text you want bolded:
```zsh
"I want this text to be bold."
```

Normally, using terminal control sequences, you would have to write:
```zsh
"I want \x1b[1mthis text\x1b[0m to be bold."
```

Ew. I mean, yeah, sure, _it works_. But it's hard to read, and even harder to remember. And there's dozens of these codes. And also, that's like, a LOT of typing just to make some puny text bold. And what's more, that doesn't even work in zshclock, since backslashes are always escaped as a safety measure to prevent dirty inputs from breaking the clock (and your terminal).

That's where flaring comes in. Instead of writing some gross escape sequence, you can write this instead:
```zsh
"I want @boldthis text@reset to be bold." # equivalent to `I want <b>this text</b> to be bold`
```

zshclock will read those flares and expand them to the correct escape sequences accordingly. But wait, it gets better. Because typing anything is a massive waste of time, each flare comes with a shorthand variant to really boost your typing speed:
```zsh
"I want @bthis text@r to be bold."
```

> But hang on! What if I want to bold the words `old man` in this sentence?
> ```zsh
> "That @bold man@r is bold!"
> ```
> That only makes "That __man__ is bold!"

Ah, keen eye! Well, zshclock prepared for that! Every flare can optionally be wrapped in parentheses:
```zsh
"That @(b)old man@r is bold!"
```

### List of Flares

Flare | Description
--- | ---
`@@` | Inserts a literal `@`
`@n` `@newline` | Inserts a newline
`@r` `@reset` | Restores the text color/style to default
`@b` `@bold` | Makes the following text __bold__
`@u` `@underline` | Makes the following text <ins>underlined</ins>
`@i` `@invert` | Swaps the foreground and background colors