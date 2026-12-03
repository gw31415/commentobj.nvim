# commentobj.nvim

Text objects for comments, powered by Neovim's built-in `vim.treesitter`.

The comment is found by its tree-sitter node at the cursor instead of `'comments'` /
`'commentstring'`, so it also works where one buffer holds several comment syntaxes:
JSX inside tsx, `<script>` / `<style>` in vue and html, code blocks in markdown, Lua
embedded in TOML, and so on.

- **inner** selects the contents of the comment, without the delimiters (always charwise).
- **around** selects the comment with its delimiters. It is linewise when the comment
  fills whole lines, and charwise for an end-of-line or inline comment.
- **around-big** is around plus the surrounding whitespace (the adjacent blank lines when
  linewise, like `ap`).

## Features

- **Where the comment is searched**, in this order:
  1. the comment at the cursor;
  2. a comment to the right of the cursor on the same line (an end-of-line comment);
  3. the nearest full-line comment *below* the cursor line, even with code in between.

  vim-textobj-comment searches upwards in step 3. This plugin searches forward, like the
  block objects (`:help ib`: "If the cursor is not inside a () block, then find the next
  "("").
- **Consecutive line comments are one comment.** Single-line comments that fill whole
  lines and follow each other are selected together.
- **Injected languages.** Every tree containing the position is looked at, so a comment
  is still found when an injection (e.g. the `comment` language for `TODO`, or luadoc) puts
  another language inside it.

## Requirements

- Neovim 0.12+
- A tree-sitter parser for the language on `'runtimepath'` (`parser/*.so`). Without a
  parser nothing is selected. `nvim-treesitter` is not required.

## Setup

No default mappings are provided. Map the `<Plug>` mappings to keys you like:

```lua
vim.keymap.set({ 'x', 'o' }, 'ic', '<Plug>(commentobj-inner)')
vim.keymap.set({ 'x', 'o' }, 'ac', '<Plug>(commentobj-around)')
vim.keymap.set({ 'x', 'o' }, 'aC', '<Plug>(commentobj-around-big)')
```

Then `dac`, `dic`, `yaC`, `vic` and so on.

The Lua API is also available: `require('commentobj').select('inner' | 'around' |
'around-big')`, to be called from a visual-mode or operator-pending mapping.

## Notes

- The delimiters removed by inner are guessed from the comment text, a built-in list, and
  `'comments'` / `'commentstring'`; they are not read from the grammar. Unusual delimiters
  may be left in place.
- For consecutive line comments, inner starts after the first delimiter and ends at the
  end of the last line, so the delimiters of the lines in between stay inside the selection.

## License

Apache-2.0
