Dodo is using Swift 2.0. Here is how to setup the previous version that is compatible with older Swift 1.2 projects.

**Add source (iOS 7+)**

Simply add [DodoDistrib.swift](https://github.com/exchangegroup/keychain-swift/blob/0.1.8/Distrib/KeychainSwiftDistrib.swift) file into your Xcode project.

**Setup with Carthage (iOS 8+)**

Alternatively, add `github "exchangegroup/Dodo" ~> 1.0` to your Cartfile and run `carthage update`.

**Setup with CocoaPods (iOS 8+)**

If you are using CocoaPods add this text to your Podfile and run `pod install`.

    use_frameworks!
    pod 'Dodo', '~> 1.0'