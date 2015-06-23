http://www.raywenderlich.com/86336/ios-8-healthkit-swift-getting-started

* Use dispatch_async(dispatch_get_main_queue()...) in the HKHealthStore requestAuthorizationToShareTypes callback, because HealthKit uses an internal thread.