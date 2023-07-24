This page documents the built-in components and renderers and showcases various configurations thereof.

## Default renderers

The default renderers attempt to mimic [trouble.nvim](https://github.com/folke/trouble.nvim)'s defaults.

![default-renderers](https://user-images.githubusercontent.com/62466569/181667632-d6725253-445e-4517-a7c5-b9ebcab4fa87.png)

```lua
diagnostics = {
  renderers = {
    file = {
      { "indent" },
      { "icon" },
      { "grouped_path" },
      { "name" },
      { "diagnostic_count", show_when_none = true },
      { "split_diagnostic_counts", left_padding = 1 },
      { "clipboard" },
    },
    diagnostic = {
      { "indent" },
      { "icon" },
      { "name" },
      { "source" },
      { "code" },
      { "position" },
    },
  }
}
```

## Showcase

Here are some customized components and renderers.

---

By [@cseickel](https://github.com/cseickel):

![image](https://user-images.githubusercontent.com/5160605/180653922-c152e05a-c727-40dd-b63d-f27e2aa675e0.png)

```lua
diagnostics = {
  components = {
    linenr = function(config, node)
      local lnum = tostring(node.extra.diag_struct.lnum + 1)
      local pad = string.rep(" ", 4 - #lnum)
      return {
        {
          text = pad .. lnum,
          highlight = "LineNr",
        },
        {
          text = "▕ ",
          highlight = "NeoTreeDimText",
        }
      }
    end
  },
  renderers = {
    file = {
      { "indent" },
      { "icon" },
      { "grouped_path" },
      { "name", highlight = "NeoTreeFileNameOpened" },
      { "diagnostic_count", highlight = "NeoTreeDimText", severity = "Error", right_padding = 0 },
      { "diagnostic_count", highlight = "NeoTreeDimText", severity = "Warn", right_padding = 0 },
      { "diagnostic_count", highlight = "NeoTreeDimText", severity = "Info", right_padding = 0 },
      { "diagnostic_count", highlight = "NeoTreeDimText", severity = "Hint", right_padding = 0 },
      { "clipboard" },
    },
    diagnostic = {
      { "indent" },
      { "icon" },
      { "linenr" },
      { "name" },
    },
  },
},
```

Note that as of [#5](https://github.com/mrbjarksen/neo-tree-diagnostics.nvim/pull/5), the diagnostic renderer can also be defined as follows:

```lua
diagnostic = {
  { "indent" },
  { "icon" },
  { "lnum", min_width = 4, right = { text = "▕ ", highlight = "NeoTreeDimText" } },
  { "message" },
}
```

And as of [#7](https://github.com/mrbjarksen/neo-tree-diagnostics.nvim/pull/7), the file renderer can be defined as below:

```lua
file = {
  { "indent" },
  { "icon" },
  { "grouped_path" },
  { "name" },
  { "split_diagnostic_counts", highlight = "NeoTreeDimText" },
  { "clipboard" },
}
```

## Built-in components

The following is a list of built-in components along with their accepted configuration options.
All components accept `highlight`.

### diagnostic_count

This component shows the number of diagnostics in the given file. Note that this only works with file items, as diagnostic counts are not internally bubbled up to directories.

Accepted options are:
- **severity** (default: `"all"`): If `"all"`, counts all diagnostics (regardless of severity) and shows no icon. If set to one of `"Error"`, `"Warn"`, `"Info"` or `"Hint"`, the count will only include diagnostics of the appropriate severity and will show an appropriate icon.
- **show_when_none** (default: `false`): Whether to show the component even if the count is zero.
- **icon_padding** (default: `1`): The amount of spaces to put between the icon (if it is shown) and the count. Note that if your icon takes up two columns, the visible space between them is one less than the value suggests.
- **left_padding** and **right_padding** (default: `1`): The amount of spaces to add to the left/right of the component text.
- **symbols** and **highlights**: see `:h neo-tree-diagnostics`.

If severity is `"all"`, the default highlight group is `NeoTreeDiagTotalCount`. Otherwise, an appropriate highlight group matching the severity is found.

### split_diagnostic_counts

This component groups together multiple [diagnostic_count](#diagnostic_count) components.

Accepted options are:
- **severities** (default: `{ "Error", "Warn", "Info", "Hint" }`): The severities to show, in order.
- **between** (default: `" "`): What to place in between the severity components. Can be a string or a table with the keys `text` and `highlight`.
- **left_padding** and **right_padding** (default: `0`): The amount of spaces to add to the left/right of the whole component. Note that this does not affect the individual diagnostic_count components.
- **show_when_none** and **icon_padding**: See [diagnostic_count](#diagnostic_count).
- **symbols** and **highlights**: see `:h neo-tree-diagnostics`.

### grouped_path

If `group_dirs_and_files` is true, this component shows the grouped path of the file. The default highlight is `NeoTreeDiagGroupedPath`.

Accepted options are:
- **no_next_padding** (default: `true`): If true, prevents neo-tree from adding padding to the right of the component text.

### icon

Unchanged for files and directories. For diagnostic items, finds the appropriate icon and highlight group matching the severity.

Accepted options are:
- **left_padding** (default `0`): The amount of spaces to add to the left of the icon.
- **right_padding** (default: `2`): The amount of spaces to add to the right of the icon. Note that if your icon takes up two columns, the visible space between them is one less than the value suggests.
- **symbols** and **highlights**: see `:h neo-tree-diagnostics`.

### name

Unchanged for files and directories, except that the root directory has `DIAGNOSTICS in` prepended. For diagnostic items, refer to [message](#message).

### position

Shows the starting position of the diagnostic.

Accepted options are:
- **left** (default: `"["`): What to place to the left of the text. Can be a string, in which case the highlight group is inherited, or it can be a table with the keys `text` and `highlight`. Set to `""` or `{}` to disable.
- **middle** (default: `", "`): What to place between the line number and the column number. Behaves like **left**.
- **right** (default: `"]"`): What to place to the left of the text. Behaves like **left**.

The default highlight group is `NeoTreeDiagPosition`.

### bufnr

Shows the buffer number where the diagnostic is located.

Accepted options are:
- **left** (default: `"#"`): See [position](#position).
- **right** (default: `""`): See [position](#position).

The default highlight group is `NeoTreeBufferNumber`.

### lnum, end_lnum, col and end_col

These components show the line and column numbers at the start or end positions of the diagnostic.

Accepted options are:
- **left** (default: `""`): See [position](#position).
- **right** (default: `""`): See [position](#position).
- **min_width** (default: `0`): The minimum width of the component text (ignoring **left** and **right**). Will pad the text with spaces to the left.

The default highlight group is `NeoTreeDiagPosition`.

### message

Shows the diagnostic message.

Accepted options are:
- **left** (default: `""`): See [position](#position).
- **right** (default: `" "`): See [position](#position).

The default highlight group is `NeoTreeDiagMessage`.

### severity

Shows the severity number of the diagnostic (if it exists).

Accepted options are:
- **left** (default: `""`): See [position](#position).
- **right** (default: `""`): See [position](#position).

The default highlight group is `NeoTreeDiagSeverityNumber`.

### source

Shows the source of the diagnostic (if it exists).

Accepted options are:
- **left** (default: `""`): See [position](#position).
- **right** (default: `" "`): See [position](#position).

The default highlight group is `NeoTreeDiagSource`.

### code

Shows the code of the diagnostic (if it exists). 

Accepted options are:
- **left** (default: `"("`): See [position](#position).
- **right** (default: `") "`): See [position](#position).

The default highlight group is `NeoTreeDiagCode`.

