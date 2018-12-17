Since commit https://github.com/ul/kak-lsp/commit/a9bea91d54e0296f519fbae53f4084d6ef6daff6 just set `ls_hover_max_lines` option, like this:

```
set global ls_hover_max_lines 40 # update 40 with your preference of how many lines to cut
```

Before that commit:

```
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