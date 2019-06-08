### Programs/utilities

* Capo - use for music transcription (click and drag handle to play note)
* Dash - offline docs
* Mochi.cards - spaced repetition
* Use Soundflower + Quicktime to make screen recordings with audio https://www.christianengvall.se/record-audio-soundflower/
* Use `caffeinate` in terminal to keep screen awake? [source](https://www.howtogeek.com/245683/how-to-prevent-your-mac-from-sleeping-with-no-additional-software/)
* Transmission - torrent app
* Gifox - gif creator
* Disk utility - use to encrypt folders into .dmg
* Be Focused - pomodoro app
* White Noise Lite - white noise app
* fzf - command line ctrlp
* **Paragon** - driver to be able to write to NTFS drives (bought)
* MacDown - markdown editor http://macdown.uranusjr.com/
* Postico - GUI for postgresql
* Use Photos app to crop with specific aspect ratios and resize images
* Color picker for xcode: http://download.panic.com/picker/

### Homebrew packages

Add to https://github.com/iqnivek/dotfiles/blob/master/install.sh

### Keyboard shortcuts

* Use `cmd + ctrl + shift + 4` (instead of usual `cmd + shift + 4`) to screenshot and copy to clipboard, and then you can `cmd + v` to paste directly into github/slack
* Hide/show dock: `command + option + d`

Files:

* To move files to external HD instead of copy: hold down command key while dragging
* Selection: `command + click` to select individual files, `shift + click` to select range

Text:

* `command + left`, `command + right` for home/end of line
* `command + up`, `command + down` for top/bottom of page
* `fn + up`, `fn + down` for pageup/pagedown
* `alt + left`, `alt + right` to move cursor word by word

Window management:

* `control + left/right` to switch desktops
* `control + up` for mission control
  * press `option` in mission control to remove desktops
* Switching windows in Chrome: `command + backtick`

Gestures:

* Mission control: `swipe up with 3 fingers`
* Show desktop: `spread with thumb and 3 fingers`

Terminal (iTerm 2)

* To move tab ordering: `command + option + shift + [ or ]`
* `command + n` to create new window, `command + (number)` to switch between windows
* Switching tabs: `command + shift + left|right`

Chrome:

* Inspector: `command + option + i`
* View source: `command + option + u`

VLC:

* Skip forward 10 seconds: `command + ctrl + left/right`
* Screenshot: `command + option + s`

iTerm2:

* Move tabs left/right: `command + option + shift + ([ or ])`
* Switch tabs: `command + #`

## Preferences

* 1Password
  * In preferences, disable `cmd + \` shortcut, conflicts with gmail/docs
* Copied
  * Preferences -> Interface -> Tone = None
* iTerm2
  * Preferences -> Profiles -> General -> Working Directory: "Reuse previous session's directory" to have new tabs open previous directory
  * Preferences -> Profiles -> Terminal -> Silence bell
* SSH - [fix prompt for SSH password](https://github.com/jirsbek/SSH-keys-in-macOS-Sierra-keychain#solutions)
* Sublime text
  * Preferences > Color Scheme > Solarized (Light)
* Chrome
  * Enable 'Warn before quitting' under Chrome menu
* Finder
  * Show hidden files in finder: `defaults write com.apple.finder AppleShowAllFiles YES && killall Finder`
  * Preferences > Advanced: [change finder search to search folder](http://osxdaily.com/2013/03/12/change-finder-search-to-look-in-current-folder-rather-than-everywhere-in-mac-os-x/)
  * Preferences > Advanced: Show file extensions
* Preferences > Trackpad
  * Point & Click - disable force click
  * More Gestures - disable "Swipe between pages"
* Magnet for window snapping
  * Remove "Up" shortcut
  * Set "Maximize" to be "control + option + alt"
* **OLD** ShiftIt for window snapping: https://github.com/fikovnik/ShiftIt/releases
  * `control + option + command + left/right`
  * rebind `control + option + command + up` to maximize (need to remove that keybinding from "up")
  * `control + option + command + -/=` to increase/decrease size
  * `control + option + command + n` to move window to other screen (for multiple monitors)
  * Alternative: https://github.com/eczarny/spectacle
* Key repeat rate
  * Use default keyboard preferences switcher (disable karabiner key repeat)
  * Key Repeat: fastest
  * Delay until repeat: 2 notches left of "short"
* Keyboard remapping for external keyboards
  * [Karabiner-elements settings (post-macOS 10.12)](http://i.imgur.com/hw3nnKc.png)
  * [Karabiner settings (OLD pre-macOS 10.12)](http://i.imgur.com/8zvoIuv.png)
* Remove mouse acceleration
  * Use Steermouse?
  * Smoothmouse - DEPRECATED - http://smoothmouse.com
    * Acceleration: "like in windows"
    * Velocity: 5th tick from the right
* Fix mouse wheel scrolling
  * Steermouse (purchased)
    * wheel up/down: 3x (lines)
  * USB overdrive
    * configure wheel up and wheel down
    * Make custom settings for XCode, increase scroll lines
* Finder: go to Finder preferences, change "New finder windows show" to be home folder

