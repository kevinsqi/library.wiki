### Homebrew packages

```
brew install the_silver_searcher
brew install rbenv ruby-build git postgresql imagemagick redis memcached qt libxml2
```

### Keyboard shortcuts

* To move files to external HD instead of copy: hold down command key while dragging
* Hide/show dock: `command + option + d`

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

VLC:

* Skip forward 10 seconds: `command + ctrl + left/right`
* Screenshot: `command + option + s`

## Preferences

* [Change finder search to search folder](http://osxdaily.com/2013/03/12/change-finder-search-to-look-in-current-folder-rather-than-everywhere-in-mac-os-x/)
* Preferences > Trackpad > More Gestures
  * Disable "Swipe between pages"
* ShiftIt for window snapping: https://github.com/fikovnik/ShiftIt/releases
  * `control + option + command + left/right`
  * rebind `control + option + command + up` to maximize (need to remove that keybinding from "up")
  * `control + option + command + -/=` to increase/decrease size
  * `control + option + command + n` to move window to other screen (for multiple monitors)
  * Alternative: https://github.com/eczarny/spectacle
* Key repeat rate
  * Use default keyboard preferences switcher (disable karabiner key repeat)
  * Key Repeat: fastest
  * Delay until repeat: 2 notches left of "short"
* Keyboard remapping for external keyboards - https://pqrs.org/osx/karabiner/
  * `Karabiner core settings -> Exclude devices -> Don't remap an internal keyboard`
  * Swap winkey with option (`Change Option_L Key`: Option_L to Command_L, `Change Command_L Key`: Command_L to Option_L)
  * Remap home/end: `Use PC Style Home/End`
* Remove mouse acceleration - http://smoothmouse.com
  * Acceleration: "like in windows"
  * Velocity: 5th tick from the right
* Fix mouse wheel scrolling
  * Steermouse (purchased)
    * wheel up/down: 3x (lines)
  * USB overdrive
    * configure wheel up and wheel down
    * Make custom settings for XCode, increase scroll lines
* Finder: go to Finder preferences, change "New finder windows show" to be home folder

### Programs/utilities

* Paragon - driver to be able to write to NTFS drives (bought)
* Mou - markdown editor http://25.io/mou/
* Postico - GUI for postgresql
* Use Photos app to crop with specific aspect ratios and resize images
* iTerm2 which allows using `command + #` to switch tabs (like ubuntu)
 * Preferences -> Profiles -> General -> Working Directory: "Reuse previous session's directory" to have new tabs open previous directory
* Color picker for xcode: http://download.panic.com/picker/
* Licecap - capture animated gifs