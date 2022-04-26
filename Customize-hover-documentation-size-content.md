Since version 6.0.0 just set `lsp_hover_max_lines` option, like this:

```kak
set global lsp_hover_max_lines 40 # update 40 with your preference of how many lines to cut
```

Before that version:

```kak
def -override -hidden lsp-show-hover -params 2 -docstring "Render hover info" %{ evaluate-commands %sh{
    # update 40 with your preference of how many lines to cut
    content=$(printf %s "$2" | head -n 40 | sed s/\'/\'\'/g)
    case $kak_opt_lsp_hover_anchor in
        true) printf "info -anchor %%arg{1} '%s'" $content;;
        *)      printf "info '%s'" $content;;
    esac
}}
```

more details can be found in the [discussion](https://github.com/ul/kak-lsp/issues/135#issuecomment-442621204)