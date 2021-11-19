To handle progress notifications, override the `lsp-handle-progress` command. For example:

```
declare-option -hidden str modeline_progress ""
define-command -hidden -params 6 -override lsp-handle-progress %{
    set global modeline_progress %sh{
        if ! "$6"; then
            echo "$2${5:+" ($5%)"}${4:+": $4"}"
        fi
    }
}
```

And then put %opt{modeline_progress} in your modelinefmt to see what language server is doing.