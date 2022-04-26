To customize error reporting you need to override `lsp-show-error` in your `kakrc`, like this

```kak
define-command -override -hidden lsp-show-error -params 1 -docstring "Render error" %{
    echo -debug "kak-lsp:" %arg{1}
}
```

Please consult `rc/lsp.kak` for more `lsp-show-*` commands which could be overridden to customize response handling.