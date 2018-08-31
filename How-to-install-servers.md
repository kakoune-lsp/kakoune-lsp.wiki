This is a short reference for installation of language servers listed in default `kak-lsp.toml` configuration.

### Rust

`rustup component add rls-preview rust-analysis rust-src`

### C, C++

See https://github.com/cquery-project/cquery/wiki/Getting-started

### JavaScript + Flow

`npm install -g flow-language-server`

or use Flow's built-in LSP server by changing `kak-lsp.toml`:

```toml
[language.javascript]
extensions = ["js", "jsx"]
roots = ["package.json"]
command = "flow"
args = ["lsp"]
```

### HTML, CSS, JSON

`npm install -g vscode-{html,css,json}-languageserver-bin`

### OCaml, ReasonML

`npm install -g ocaml-language-server`

### Haskell

See https://github.com/haskell/haskell-ide-engine#installation

### Python

`pip install 'python-language-server[all]'`

### Go

`go get -u github.com/sourcegraph/go-langserver`

### PHP

See https://github.com/felixfbecker/php-language-server#installation

Then in `kak-lsp.toml` add

```toml
[language.php]
extensions = ["php"]
roots = ["composer.json"]
command = "php"
args = ["path/to/php-language-server.php"]
```

Where you change `path/to/php-language-server.php` to the path to the `php-language-server.php` file. 

### Bash

`npm i -g bash-language-server`

### Dart

See https://github.com/natebosch/dart_language_server#installing

`pub global activate dart_language_server`