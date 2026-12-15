# Hyperswitch iOS SDK

## Usage

Add the package with Swift Package Manager (Xcode: File > Add Package Dependencies…). It needs
iOS 15.1 or later and Xcode 27.1 or later:

```swift
.package(url: "https://github.com/juspay/hyperswitch-sdk-ios-spm", from: "1.0.0")
```

Then add the products your app uses and import the SDK you use: `import Hyperswitch` or
`import HyperswitchPaymentMethods`.

| Product | Adds |
| :-- | :-- |
| `Hyperswitch` | Payment sheet, widgets, headless payments | 
| `HyperswitchPaymentMethods` | Card form and card fields for tokenization  |
| `HyperswitchScanCard` | Card scanning | 
| `HyperswitchNetcetera3DS` | Netcetera 3DS | 
| `HyperswitchSentry` | Crashlytics |
<!-- | `HyperswitchPayPal` | PayPal |  -->
<!-- | `HyperswitchAirborne` | Over-the-air updates of the SDK's JavaScript | -->

## License

- [Hyperswitch iOS SDK License](LICENSE)
