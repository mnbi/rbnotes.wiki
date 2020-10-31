A short example to use `rbnotes` with `fzf`:

Ruby program:

```ruby
#!/usr/bin/env ruby

require "io/console"
require "open3"

while true
  Open3.pipeline(["rbnotes", "list"], ["fzf"], ["rbnotes", "show"])
  puts "---- Hit any key to continue (Q to quit)"
  break if ["Q", "q"].include?(STDIN.getch)
end
```

Shell function for `zsh`:
```shell
function rbv() {
    while :
    do
	rbnotes list | fzf | rbnotes show
	read -k 1 key"?---- Hit any key to continue (Q to quit):"
	echo
	if [ "$key" = "q" ]; then
	    break
	fi
    done
}
```