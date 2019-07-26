* **Rename current file: `:Gmove <ctrl-r>%`** [source](https://stackoverflow.com/a/13501814/341512)
* **To open current file in Sublime(etc) for easier copy/paste: `:! subl %`**
* **To paste LAST COPIED instead of LAST DELETED text, use `"0p` instead of `p`. [See this](https://stackoverflow.com/a/1504373/341512).** Can also assign pastes to different registers.
* Run tests on save: `:autocmd BufWritePost * !run_tests.sh` (view with `:autocmd BufWritePost *`)
* **To replace selected search matches from `*`, do `%s//newtext/g` which uses last searched pattern [(source)](https://www.reddit.com/r/vim/comments/19sm9v/replace_all_instances_of_currently_highlighted/)**
* **To copy into system clipboard, select text with visual mode and then type `"+y"`** https://stackoverflow.com/a/7747906/341512 - this requires `+xterm_clipboard` https://stackoverflow.com/questions/20418957/how-to-change-vim-from-xterm-clipboard-to-xterm-clipboard-in-mac-os-x-10-9
* Use [vim-commentary](https://vimawesome.com/plugin/commentary-vim) `gcc` to toggle line comment, visual mode `gc` to comment block
* **`:Gbrowse` to open current file on github.com**
* Modern vim tools: https://statico.github.io/vim3.html
* **To edit another file in the same directory as the current file:** in command mode (after typing a colon), type Ctrl-R then % to insert the name of the current file. The inserted name can then be edited to create a similar name.
* Regex capture groups: need to escape the parens - `%s/\(.*\)/\1/g`
* Search and replace with interactive confirmation prompts: `%s/old/new/gc`
* yank in: put cursor within a quote-delimited (or other delimited) hunk, and do `yi"` (or `yi<delimiter>`) to grab text between delimiters
* Copy and pasting from terminal: `ctrl+shift+c`, `ctrl+shift+v`
* `gf` command to jump to partial + `ctrl+i`/`ctrl+o` to go back
* inline git-blame - `:Gblame`


#### Re-index ctrlp file list

`ctrl+p`, then `F5`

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
