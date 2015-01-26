* Copy and pasting from terminal: `ctrl+shift+c`, `ctrl+shift+v`
* `gf` command to jump to partial + `ctrl+i`/`ctrl+o` to go back
* inline git-blame - `:Gblame`


#### Do the same command in multiple open tabs
```
:tabdo <command>
:tabdo %s/foo/bar/g
:tabdo e
:wa, :qa
```

#### Rearrange/move tab
```
:tabm <index>
:tabm  # no argument moves it to the end
```
