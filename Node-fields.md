This page documents the available fields of nodes in this source. These are useful when customizing components or mappings.
For clarity's sake, assume the given node is bound to `node`.

### Files
Along with any other field the file node may have, if the config option `group_files_and_dirs` is true, the grouped path is found in `node.extra.grouped_path`.

### Diagnostics
Diagnostic nodes include the diagnostic's information (see `:h diagnostic-structure`) in `node.extra.diag_struct`.
Other fields include:
- `node.type`: is always `"diagnostic"`
- `node.path`: the full path to the file the diagnostic is located in
- `node.name`: equal to the diagnostic message