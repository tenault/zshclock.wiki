zshclock uses a special syntax for text formatting, similar to escape codes like `\n` or `\e`.

### Examples

Let's say you have some text you want bolded:
```zsh
"I want this text to be bold."
```

Normally, using terminal control sequences, you would write:
```zsh
"I want \x1b[1mthis text\x1b[0m to be bold."
```

Ew. I mean, yeah, sure, _it works_. But it's hard to read, and even harder to remember. And there's dozens of these codes. And also, that's like, a LOT of typing just to make some puny text bold.

That's where zshclock flaring comes in. Instead of writing a terminal escape sequence, you can write this instead:
```zsh
"I want @bold this text @reset to be bold." # equivalent to `I want <b>this text</b> to be bold`
```

zshclock will read that flare and expand it to the correct escape sequence accordingly. But wait, it gets better. These flares all do the same thing too:
```zsh
"I want @boldthis text@reset to be bold." # I want <b>this text</b> to be bold
"I want@bold this text @resetto be bold." # I want<b> this text </b>to be bold
```

So are these:
```zsh
"I want @b this text @r to be bold."
"I want @bthis text@r to be bold."
"I want@b this text @rto be bold."
```

Ever the clever program, zshclock correctly parses flares whether they're followed by a space or not.

> [!NOTE]
> The only flare this spacing rule _doesn't_ apply to is `@n`, which acts as a newline and preserves spaces before and after it. 

> But hang on! What if I want to bold the words `old man` in this sentence?
> ```zsh
> "That @bold man is@r bold!"
> ```
> That only makes "That __man__ is bold!"

Ah, keen eye! Well, zshclock prepared for that! Every flare can optionally be wrapped in parentheses:
```zsh
"That @(b)old man@r is bold!"
```

And just to show off, even though you don't need to use parentheses and spaces together, zshclock still correctly expands flares that do that anyway:
```zsh
"That @(b) old man @(r) is bold!" # No double spaces here!
```

### List of Flares

Flare | Description
--- | ---
`@n` | Inserts a newline
`@r` `@reset` | Restores the text color/style to default
`@b` `@bold` | Makes the following text bold