## Description
**tmux** is an open-source terminal multiplexer. It allows multiple terminal sessions to be accessed simultaneously in a single window. (In other words, it allows you to edit a file using vim and run jshell for testing in the same terminal window!) <br>
You can switch between sessions to save time while working on your code instead of having to close vim or switch around different terminals.

## How to use tmux
Starting a new tmux session.
```
$ tmux
```

By default, you can enter tmux’s command mode by using a keyboard sequence called the prefix shortcut. The default is `CTRL+b`, but in PE node, the default is `CTRL+a`. (You can customise the prefix shortcut by creating/editing the `~/.tmux.conf` file)

## Useful commands
| Hotkey | Description |
| --- | --- |
| `CTRL+b` `%`  (i.e. `CTRL+b` `SHIFT+5`) | Split current pane horizontally into two panes |
| `CTRL+b` `"`  (i.e. `CTRL+b` `SHIFT+'`) | Split current pane vertically into two panes |
| `CTRL+b` `o` / `CTRL+b` `;` / `CTRL+b` `UP/DOWN/LEFT/RIGHT` | Go to the next pane |
| `CTRL+b+UP/DOWN/LEFT/RIGHT` | Resize current pane |
| `CTRL+b` `[` `UP/DOWN/LEFT/RIGHT` (`q` to quit) | Scrolling with keys |
| `CTRL+b` `x` / `exit` | Close the current pane |
| `CTRL+b` `c` | Create a new tab |
| `CTRL+b` `<number>` | Switch to the tab at the specified number |
| `CTRL+b` `d` | Detach the tmux session |
