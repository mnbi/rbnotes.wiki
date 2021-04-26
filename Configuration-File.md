The `rbnotes` command reads the configuration file during its startup.
This section describes the specification of the configuration file.

## Location

Searches the configuration file in the following order:

1. `$XDG_CONFIG_HOME/rbnotes/config.yml`
2. `$HOME/.config/rbnotes/config.yml`

None of them is found, then the default configuration is used.

The global option `-c CONF_FILE` will override the location.

## Content

The format of the configuration file must be written in YAML.

The configuration of `rbnotes` is represented as a Hash object in the
program code.  So, each line of the configuration YAML looks like:

> name: value

Name must be written as Ruby's symbol, such `:repository_type`.  On
the other hand, value will be written in 2 types.  Some are Ruby's
symbols, the others are strings surrounded with double/single
quotations.

A real example:

``` yaml
---
:run_mode: :production
:repository_type: :file_system
:repository_name: "notes"
:repository_base: "~"
:pager: "bat -l md"
:editor: "/usr/local/bin/emacsclient"
```

The content is identical to `conf/config.yml`.

## Variables

### :run-mode (mandatory)

- :production (default)
- :development
- :test

The run-mode affects to behavior of `rbnotes`, such logging
information, the location of the repository, ..., etc.

### :repository_type (mandatory)

- :file_system (default)

This value depends on classes those derived from
`Textrepo::Repository` of `textrepo`.  Currently (`textrepo` 0.4.x),
Textrepo::FileSystemRepository is the only one class usable for
`rbnotes`.

### :repository_name (mandatory)

User can set an arbitrary string as this value.  However, the value
will be used as a part of the repository location in the file system.
Some characters in the string may cause a problem.

In addition to this, the run-mode affects the actual value when it is
used in the program.

| original | :production | :development | :test      |
|:------   |:------------|:-------------|:-----------|
| notes    | notes       | notes_dev    | notes_test |

### :repository_base (mandatory)

This value is used as a base directory of the repository.  That is,
the values constructs the root path of the repository with
the `:repository_name` value.  It would be:

> :repository_base/:repository_name

The value is recommended to be an absolute path in the production
time, since relative path will be expanded with the current working
directory.  However, in the development and testing time, the relative
path may be useful.  See `conf/config_deve.yml` or
`conf/config_test.yml`.

The short-hand notation of the home directory ("~") is usable.

### Miscellaneous variables (optional)

- :pager : specify a pager program
- :editor : specify a editor program
- :searcher: specify a program to perform search
- :searcher_options: specify options to pass to the searcher program

Be careful to set `:searcher` and `:searcher_options`. The searcher
program must be expected to behave equivalent to `grep` with `-inRE`.
At least, its output must be the same format and it must runs
recursively to a directory.

If your favorite searcher is one of the followings, see the default
options which `textrepo` sets for those searchers.  In most cases, you
don't have to set `:searcher_options` for them.

| searcher | default options in `textrepo`                      |
|:---------|:---------------------------------------------------|
| `grep`   | `["-i", "-n", "-H", "-R", "-E"]`                   |
| `egrep`  | `["-i", "-n", "-H", "-R"]`                         |
| `ggrep`  | `["-i", "-n", "-H", "-R", "-E"]`                   |
| `gegrep` | `["-i", "-n", "-H", "-R"]`                         |
| `rg`     | `["-S", "-n", "--no-heading", "--color", "never"]` |
| `ugrep`  | `["-i", "-n", "-H", "-R", "--color=never"]`        |

Those searcher names are used in macOS (with Homebrew).  Any other OS
might use different names.

- `grep` and `egrep` -> BSD grep (macOS default)
- `ggrep` and `gegrep` -> GNU grep
- `rg` -> [ripgrep](https://github.com/BurntSushi/ripgrep)
- `ugrep` -> [ugrep](https://github.com/Genivia/ugrep)

If the name is different, `:searcher_options` should be set with the
same value.  For example, if you system use the name `gnugrep` as GNU
grep, and you want to use it as the searcher (that is, set `gnugrep`
to `:searcher`), you should set `:searcher_options` value with `["-i",
"-n", "-R", "-E"]`.

### Default values for mandatory variables

All mandatory variables have their default values.  Here is the list
of them:

| variable         | default value |
|:-----------------|:--------------|
| :run_mode        | :production   |
| :repository_type | :file_system  |
| :repository_name | "notes"       |
| :repository_base | "~"           |