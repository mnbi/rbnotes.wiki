The completion function for `zsh` is defined in the following file:

- `etc/zsh/_rbnotes`

Copy the file into the `fpath` directory.  In macOS (Catalina, 10.15.7; installed Homebrew), `fpath` contains the following directory:

1. `/usr/local/share/zsh/site-functions` (created by Homebrew)
2. `/usr/share/zsh/site-functions`
3. `/usr/share/zsh/5.7.1/functions`

To write into some of those directories, you may need to `su` to get enough privileges.

Or, if you copy the file into somewhere in your home directory, put the following code into your configuration of `zsh` (such `.zshrc`).  This assumes to copy as `~/conf/completions/_rbnotes`.

``` shell
fpath+=~/conf/completions
```

When the file is put the appropriate directory, then one more thing to enable the completion.  Do the following commands:

``` shell
cd; rm .zcompdump; compinit
```

The meaning is:

1. `cd` to the top of home direcotry,
2. `rm` the file `.zcompdump`
3. re-build `.zcompdump`