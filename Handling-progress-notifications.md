To handle progress notifications (`window/progress` extension of LSP) override the `lsp-handle-progress` command. For example:

```
declare-option -hidden str modeline_progress ""
define-command -hidden -params 4 -override lsp-handle-progress %{
  set global modeline_progress %sh{
    echo $1${2:+": $2"}${3:+" $3%"}${4:+" ✓"}
  }
}
```

And then put %opt{modeline_progress} in your modelinefmt to see what language server is doing.