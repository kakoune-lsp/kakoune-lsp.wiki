This is a short reference for installation of language servers listed in default `kak-lsp.toml` configuration.

### Rust

`rustup component add rust-analyzer rust-src`

### [Crystal](https://crystal-lang.org)

[crystalline](https://github.com/elbywan/crystalline)

### Clojure

To install, follow https://clojure-lsp.io/installation/, then add it to `~/.config/kak-lsp/kak-lsp.toml`.

``` toml
[language.clojure]
filetypes = ["clojure"]
roots = ["project.clj", "deps.edn", ".lsp/config.edn", ".git/"]
command = "clojure-lsp"
```

### C, C++

See https://clangd.llvm.org/.

If you prefer [ccls](https://github.com/MaskRay/ccls), change `language.c_cpp` section in `kak-lsp` to something like this:

```toml
[language.c_cpp]
filetypes = ["c", "cpp"]
roots = ["compile_commands.json", ".ccls", ".git"]
command = "ccls"
# Disable additional information in autocompletion menus that Kakoune inserts into the buffer until https://github.com/ul/kak-lsp/issues/40 gets fixed
args = ["--init={\"completion\":{\"detailedLabel\":false}}"]
```

and refer https://github.com/MaskRay/ccls/wiki for installing and configuring ccls itself.

`kak-lsp`supports nearly all ccls lsp extensions, including semantic highlighting, navigations, and special cross references. See the `ccls-{navigate,vars,inheritance,member,call}` kak functions for a reference. They are also described in the ccls wiki.

### JavaScript

Refer to the [TypeScript section](https://github.com/kak-lsp/kak-lsp/wiki/How-to-install-servers#typescript).

_**Outdated**_

_Via SourceGraph, see: https://github.com/sourcegraph/javascript-typescript-langserver_

_```toml_
_[language.javascript]_
_filetypes = ["javascript"]_
_roots = ["package.json"]_
_command = "language-server-stdio"_
_```_

### JavaScript + Flow

`npm install -g flow-bin`

### Typescript

with https://github.com/theia-ide/typescript-language-server
```
npm install -g typescript
npm install -g typescript-language-server
```

```toml
[language.typescript]
filetypes = ["typescript"]
roots = ["package.json"]
command = "typescript-language-server"
args = ["--stdio"]
```

or alternatively Sourcegraphs implementation https://github.com/sourcegraph/javascript-typescript-langserver :
```
npm install -g typescript
npm install -g javascript-typescript-langserver

```

```toml
[language.typescript]
filetypes = ["typescript"]
roots = ["package.json", "tsconfig.json"]
command = "javascript-typescript-stdio"
```

### Deno
Deno has official support for the LSP (from version 1.6.0). Just make sure `deno` command is available in `PATH`.
```toml
[language.typescript]
filetypes = ["typescript"]
roots = [".git"]
command = "deno"
args = ["lsp"]
[language.typescript.settings.deno]
enable = true
lint = true
```
[Source](https://deno.land/manual/getting_started/setup_your_environment#example-for-kakoune)

### HTML, CSS, JSON

`npm install -g vscode-{html,css,json}-languageserver-bin`

The code is extracted from vscode itself and modules have the following dependencies hierarchy: `bin` → `server` → `service`

#### HTML

- https://github.com/vscode-langservers/vscode-html-languageserver-bin
  - https://github.com/vscode-langservers/vscode-html-languageserver
    - https://github.com/microsoft/vscode-html-languageservice

#### CSS

- https://github.com/vscode-langservers/vscode-css-languageserver-bin
  - https://github.com/vscode-langservers/vscode-css-languageserver
    - https://github.com/microsoft/vscode-css-languageservice

#### JSON

- https://github.com/vscode-langservers/vscode-json-languageserver-bin
  - https://github.com/vscode-langservers/vscode-json-languageserver
    - https://github.com/microsoft/vscode-json-languageservice

### OCaml, ReasonML

- https://github.com/ocaml/ocaml-lsp

`opam install ocaml-lsp-server`

### Haskell

language server: https://github.com/haskell/haskell-language-server#kakoune

ide engine: (deprecated) https://github.com/haskell/haskell-ide-engine#installation

### Ruby

- Language: [Ruby]
- Server: [Solargraph] or [Ruby LSP]
- Commit: [#272]

By default `kak-lsp` uses `solargraph` language server.

#### Installation

``` sh
gem install solargraph
```

#### Configuration

`~/.config/kak-lsp/kak-lsp.toml`

``` toml
[language.ruby]
filetypes = ["ruby"]
roots = ["Gemfile"]
command = "solargraph"
args = ["stdio"]
```
or alternatively, if solargraph needs to run in [bundler](https://bundler.io/):
``` toml
[language.ruby]
filetypes = ["ruby"]
roots = ["Gemfile"]
command = "bundle"
args = ["exec", "solargraph", "stdio"]
```

If you prefer using `ruby-lsp`, install it with:

```sh
gem install ruby-lsp
```

and then use the following config in your `kak-lsp.toml`:

``` toml
[language.ruby]
filetypes = ["ruby"]
roots = ["Gemfile"]
command = "ruby-lsp"
args = ["stdio"]
```

[Ruby]: https://ruby-lang.org
[Ruby LSP]: https://github.com/Shopify/ruby-lsp
[Solargraph]: https://solargraph.org
[#272]: https://github.com/ul/kak-lsp/pull/272

### Python

- Language: [Python]
- Server: [python-lsp-server]

#### Installation

``` sh
pip install 'python-lsp-server[all]'
```

Recommended way to install is using `virtualenv`, available by default in `python3`.

``` sh
python -m venv /path/to/virtualenv # use a real path in file system
# activate virtualenv for bash or zsh (for fish use activate.fish)
source /path/to/virtualenv/bin/activate # use a real path in file system
pip install 'python-lsp-server[all]'
```
Usually, `virtualenv` directories are stored under `~/.local/share/virtualenvs`.
#### Configuration

If installation is done within `virtualenv`, add it to your `SHELL` env variable - `$PATH`.

Edit `~/.config/kak-lsp/kak-lsp.toml` to add following configuration,

```toml
[language.python]
filetypes = ["python"]
roots = ["requirements.txt", "setup.py", ".git", ".hg"]
command = "pylsp"
offset_encoding = "utf-8"
```

[Python]: https://python.org
[python-lsp-server]: https://github.com/python-lsp/python-lsp-server


### Go

By default `kak-lsp` uses `gopls` language server.

See https://github.com/golang/tools/blob/master/gopls/doc/user.md#installation for installation instructions.

If you want to use `gopls` for formatting on save, including adding/removing imports, use this (vscode-go does the same):

```kak
hook global BufWritePre .*[.]go %{
    try %{ lsp-code-action-sync '^Organize Imports$' }
    lsp-formatting-sync
}
```

If you prefer using `go-langserver`, install it with

```
go get -u github.com/sourcegraph/go-langserver
```

and then use the following config in your `kak-lsp.toml`:

```toml
[language.go]
filetypes = ["go"]
roots = ["Gopkg.toml", "go.mod", ".git", ".hg"]
command = "go-langserver"
args = ["-mode", "stdio", "-gocodecompletion"]
```

### PHP (Intelephense)

Install the server component globally using `npm`:

```
npm i -g intelephense
```

Then in `kak-lsp.toml` add the following, where `<path-to-intelephense>` is the output of `which intelephense`:

```toml
[language.php]
filetypes = ["php"]
roots = ["composer.json"]
command = "node"
args = ["<path-to-intelephense>"]
```

### PHP (PHP Language Server)

Install globally according to the [installation instructions](https://github.com/felixfbecker/php-language-server#installation). For ArchLinux you may install through the AUR: https://aur.archlinux.org/packages/php-language-server/

Then in `kak-lsp.toml` add

```toml
[language.php]
filetypes = ["php"]
roots = ["composer.json"]
command = "php"
args = ["path/to/php-language-server.php"]
```

Where you change `path/to/php-language-server.php` to the path to the `php-language-server.php` file. You can use `composer g show felixfbecker/language-server` to get the path to the global installation, then append `bin/php-language-server.php` to get the path.

### PHP (Psalm)

Install it to your project according to the [installation instructions](https://psalm.dev/docs/running_psalm/installation/). Once installed, you can configure your `kak-lsp.toml` as follows:

```toml
[language.php]
filetypes = ["php"]
roots     = ["composer.json"]
command   = "php"
args      = ["vendor/bin/psalm-language-server"]
```

Despite not being an absolute path, this will still work as the context of execution of the `php` command is where your `composer.json` file is.

### Bash

`npm i -g bash-language-server`

### Dart

See https://github.com/natebosch/dart_language_server#installing

`pub global activate dart_language_server`

### D
Install the [D Language Server](https://github.com/d-language-server/dls/blob/v0.18.2/README.md) by running `dub fetch dls`, then `dub run dls:bootstrap`. The second command will print the location where dub installed the server. You will need to place this executable on your path, e.g. by making the path absolute (dub will likely print a relative path) and creating a symlink `sudo ln -s <absolute path to dls> /usr/local/bin/dls`.

### Nim

- Language: [Nim](https://nim-lang.org)
- Server: [nimlsp](https://github.com/PMunch/nimlsp)

`nimble install nimlsp`

```toml
[language.nim]
filetypes = ["nim"]
roots = ["*.nimble", ".git"]
command = "nimlsp"
args = ["path/to/nim/installation"] # optional (if installed from nimble or path wasn't provided at compiletime)
```

### Elm

You may be able to install the [elm-language-server](https://github.com/elm-tooling/elm-language-server) with npm:

`npm install -g elm-language-server'

If this doesn't work, or to install the latest version of the elm-language-server, clone the repo and compile it:

```
git clone git@github.com:elm-tooling/elm-language-server.git
cd elm-language-server
npm install
npm run compile
npm link
```

Then, you should be able to run the language server with the following command:

`elm-language-server --stdio`

Installation of [elm-test](https://github.com/elm-explorations/test) and [elm-format](https://github.com/avh4/elm-format) is normally done with npm:
```
npm install -g elm-test
npm install -g elm-format
```

### LaTeX

- Language: [LaTeX](https://www.latex-project.org)
- Server: [texlab](https://github.com/latex-lsp/texlab)

Install [texlab](https://repology.org/project/texlab/versions) from your distribution’s repo. If not available, follow [texlab’s installation instructions](https://texlab.netlify.com/docs#installation). 

### YAML

- Language: [YAML](https://yaml.org/)
- Server: [yaml-language-server](https://github.com/redhat-developer/yaml-language-server)

```
npm install -g yaml-language-server
```

### Svelte

- Language: [Svelte](https://svelte.dev/)
- Server: [svelte-language-server](https://github.com/sveltejs/language-tools/tree/master/packages/language-server)

```
npm install -g svelte-language-server
```

```toml
[language.svelte]
filetypes = ["svelte"]
roots = ["package.json"]
command = "svelteserver"
args = ["--stdio"]
```

Then make sure that you have [svelte support](https://github.com/mawww/kakoune/pull/3859) in kakoune or set the `filetypes = ["html"]`

### Zig

Server: [zls](https://github.com/zigtools/zls), see also https://github.com/zigtools/zls/wiki/Installing-for-Kakoune

### GDScript (Godot)

Requires [netcat](http://netcat.sourceforge.net/).

```toml
[language.gdscript]
filetypes = ["gd", "gdscript"]
roots = [".import"]
command = "nc"
args = ["localhost", "6008"]
```

### Dhall

Server: [dhall-lsp-server](https://github.com/dhall-lang/dhall-haskell/tree/master/dhall-lsp-server#installation)

```toml
[language.dhall]
filetypes = ["dhall"]
roots = []
command = "dhall-lsp-server"
```
