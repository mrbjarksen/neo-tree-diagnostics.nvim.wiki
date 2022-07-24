This page documents the built-in components and renderers and showcases various configurations thereof.

## Built-in components

The following is a list of built-in components along with their accepted configuration options.
All components accept `highlight`.

### diagnostic_count

This component shows the number of diagnostics in the given file. Note that this only works with file items, as diagnostic counts are not internally bubbled up to directories.

Accepted options are:
- **severity** (default: `nil`): If `nil`, counts all diagnostics (regardless of severity) and shows no icon. If set to one of `"Error"`, `"Warn"`, `"Info"` or `"Hint"`, the count will only include diagnostics of the appropriate severity and will show an appropriate icon.
- **show_when_none** (default: `false`): Whether to show the component even if the count is zero.
- **icon_padding** (default: `1`): The amount of spaces to put between the icon (if it is shown) and the count. Note that if your icon takes up two columns, the visible space between them is one less than the value suggests.
- **left_padding** and **right_padding** (default: `1`): The amount of spaces to put to the left/right of the component text.

If severity is `nil`, the default highlight group is `TabLineSel`. Otherwise, an appropriate highlight group matching the severity is found.

### grouped_path

If `group_dirs_and_files` is true, this component shows the grouped path of the file. The default highlight is `NeoTreeDirectoryName`.

### icon

Unchanged for files and directories. For diagnostic items, finds the appropriate icon and highlight group matching the severity.

### name

Unchanged for files and directories, except that the root directory has `DIAGNOSTICS in` prepended. For diagnostic items, the text is the diagnostic message and the default highlight is `NeoTreeFileNameOpened`.

### source

Shows the source of the diagnostic (if it exists). The default highlight group is `Comment`.

### code

Shows the code of the diagnostic (if it exists) in parentheses. The default highlight group is `Comment`.

### position

Shows the position of the diagnostic in the format `[<lnum>, <col>]`. The default highlight group in `LineNr`.

## Default renderers

The default renderers attempt to mimic [trouble.nvim](https://github.com/folke/trouble.nvim)'s defaults.

![default-renderers](https://user-images.githubusercontent.com/62466569/180657847-507c9915-146b-435e-8840-29e7e468fa0f.png)

```lua
diagnostics = {
  renderers = {
    file = {
      { "indent" },
      { "icon" },
      { "grouped_path" },
      { "name" },
      { "diagnostic_count", show_when_none = true },
      { "diagnostic_count", severity = "Error", right_padding = 0 },
      { "diagnostic_count", severity = "Warn", right_padding = 0 },
      { "diagnostic_count", severity = "Info", right_padding = 0 },
      { "diagnostic_count", severity = "Hint", right_padding = 0 },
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

By @cseickel:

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