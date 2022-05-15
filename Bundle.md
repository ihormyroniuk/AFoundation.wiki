## Localization

### Code Snippet

```Swift
import Foundation

private class Class { }

extension Bundle {
    
    private static var localizedBundles: [String: Bundle] = [:]
    
    class func localizedFor(language: String, region: String?) -> Bundle? {
        var resource = language
        if let region = region {
            resource += "_\(region)"
        }
        if let bundle = localizedBundles[resource] {
            return bundle
        } else {
            let resource = language
            let type = "lproj"
            if let path = Bundle(for: Class.self).path(forResource: resource, ofType: type) {
                let bundle = Bundle(path: path)
                localizedBundles[resource] = bundle
                return bundle
            } else {
                return nil
            }
        }
    }
    
}
```

### References

[Documentation Archive | Localized Resources in Bundles](https://developer.apple.com/library/archive/documentation/CoreFoundation/Conceptual/CFBundles/BundleTypes/BundleTypes.html#//apple_ref/doc/uid/10000123i-CH101-SW7)
