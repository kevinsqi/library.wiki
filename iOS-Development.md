### XCode

* Viewing iOS simulator crashes - `Simulator => Debug => Open System Log..`, go to `~/Library/Logs/CrashReporter/MobileDevice`
* Viewing device log crashes - `Window => Devices => View Device Logs`
* cocoapods: use `bundle exec pod install` instead of just `pod install`
* Upgrading framework (e.g. ios-charts):
  * Remove from Embedded Binaries
  * Remove from Frameworks in left sidebar
  * Add back to Embedded Binaries
  * Change target to Charts-iOS > Generic iOS device, and build
* Preferences
  * Enable line numbers
  * Disable code folding ribbon
  * Disable automatically insert closing braces
  * Enable "Including whitespace-only lines"
* Swift class missing?
  * Add a class to test group (or other targets) in "Target Membership" (right sidebar in Xcode) to have it accessible to other swift files
* Enable exception breakpoint: http://www.raywenderlich.com/10209/my-app-crashed-now-what-part-1
* Can only do `Project -> Archive` when target is "iOS Device" (not iPhone simulator)
* Use tabs
  * `command + t` to open, `command + w` to close, `command + shift + [` to switch
* Use Charles to look at SSL network requests
  * Close iOS simulator
  * Go to Help > SSL Proxying > Install Charles Root Certificate in iOS Simulators
  * Go to Proxy > SSL Proxying Settings, and add host
* Ctrlp equivalent: `command + shift + o`
* Jump to method definition by holding `command` and clicking on method
* Get variable/function type declarations by holding `option` and clicking
* Preferences -> Text Editing: check line numbers, uncheck "automatically insert closing braces" (and brackets)
* Use `control + .` to scroll through autocomplete suggestions (instead of arrow keys)
* When working with cocoapods, open .xcworkspace, not .xcproject
* Find in workspace: `command + shift + f`
* Clearing derived data: http://stackoverflow.com/questions/18933321/deleting-contents-from-xcode-derived-data-folder
* Refresh app entitlements: XCode > Preferences > Accounts > (your account) > View Details and then hit refresh under provisioning profiles
* HealthKit: Use dispatch_async(dispatch_get_main_queue()...) in the HKHealthStore requestAuthorizationToShareTypes callback, because HealthKit uses an internal thread.

### App icons

* Use makeappicon.com
* In Images.xcassets, right click on pane with AppIcon and select "Import", and choose the makeappicon export

### Testing push notifications with APNS and rails

* [Go through this to generate a .pem file on the server](http://stackoverflow.com/questions/21250510/generate-pem-file-used-to-setup-apple-push-notification/21253261#21253261)
* Use the APNS gem to deliver the notification

### Swift

* Protocol conformance https://github.com/raywenderlich/swift-style-guide#protocol-conformance

### Performance profiling

* `Product > Profile`. Run Time Profiler. Check `Hide System Libraries` in right sidebar.

### Creating Vendor subfolder to store frameworks

* `mkdir Vendor`
* Move framework folders to Vendor
* In Xcode's right sidebar, change Location of framework
* In Build Settings, for each relevant target, under Framework Search Paths, add `$(PROJECT_DIR)/Vendor`

### Interface builder

* Create an unwind segue in storyboard by right clicking from top of the view (leftmost of the 3 items) to the "Exit" item, and define a segue. Add an identifier and then call the segue by identifier.

### iOS Provisioning

* Testflight: for new versions to trigger email, need to toggle switch on and off: http://stackoverflow.com/a/27551181/341512
* http://stackoverflow.com/questions/629057/iphone-can-a-dev-other-than-team-agent-build-an-app-for-distribution
* [Distributing private key with .p12 file for signing production release](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/MaintainingCertificates/MaintainingCertificates.html#//apple_ref/doc/uid/TP40012582-CH31-SW15)

### Images and Assets

* To add an image, right click on assets folder and select "Add Files to ..."
* Creating @2x, @3x sizes from SVGs: http://superuser.com/a/528521/147218
  `/Applications/Inkscape.app/Contents/Resources/bin/inkscape --export-png output.png -w 1024 -h 768 input.svg`

### iOS Simulator

* To time travel, you can change the OSX system clock and re-run the app


### WatchKit

How to test

* Run parent app on device first, then stop it in Xcode
* Run watch app

Tips

* Make sure "Show App on Apple Watch" is enabled for the app
* If watch is unpaired, make sure iPhone has wifi/bluetooth on
* If testing local notifications on a real watch, have the iPhone be asleep so the Watch receives the notification:  http://stackoverflow.com/a/29514875/341512