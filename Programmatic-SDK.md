*(Please make sure to follow the [Installation Instructions](Installation-Instructions) first.)*

### Importing Required Frameworks

Any source files that need to use the Filestack iOS SDK should import `Filestack` and `FilestackSDK` frameworks:

```swift
import Filestack
import FilestackSDK
```

### Instantiating a Filestack object

```swift
// Initialize a `Policy` with the expiry time and permissions you need.
let oneDayInSeconds: TimeInterval = 60 * 60 * 24 // expires tomorrow
let policy = Policy(// Set your expiry time (24 hours in our case)
                    expiry: Date(timeIntervalSinceNow: oneDayInSeconds),
                    // Set the permissions you want your policy to have
                    call: [.pick, .read, .store])

// Initialize a `Security` object by providing a `Policy` object and your app secret.
// You can find and/or enable your app secret in the Developer Portal.
guard let security = try? Security(policy: policy, appSecret: "YOUR-APP-SECRET") else {
    return
}

let filestack = Filestack(apiKey: "YOUR-API-KEY", security: security)
```

### Uploading Local Files

```swift
let localURL = URL(string: "file:///an-app-sandbox-friendly-local-url")!

let uploadRequest = filestack.upload(from: localURL, uploadProgress: { (progress) in
    // Here you may update the UI to reflect the upload progress.
    print("progress = \(String(describing: progress))")
}) { (response) in
    // Try to obtain Filestack handle
    if let json = response?.json, let handle = json["handle"] as? String {
        // Use Filestack handle
    } else if let error = response?.error {
        // Handle error
    }
}
```

### Uploading Photos and Videos from the Photo Library or Camera

```swift
// The view controller that will be presenting the image picker.
let presentingViewController = self

// The source type (e.g. `.camera`, `.photoLibrary`)
let sourceType: UIImagePickerControllerSourceType = .camera

let uploadRequest = filestack.uploadFromImagePicker(viewController: presentingViewController, sourceType: sourceType, uploadProgress: { (progress) in
    // Here you may update the UI to reflect the upload progress.
    print("progress = \(String(describing: progress))")
}) { (response) in
    // Try to obtain Filestack handle
    if let json = response?.json, let handle = json["handle"] as? String {
        // Use Filestack handle
    } else if let error = response?.error {
        // Handle error
    }
}
```

In both uploading examples, an upload may be cancelled at anytime by calling `cancel()` on the `MultipartUpload` object returned by any of the functions above:

```swift
uploadRequest.cancel()
```

### Listing contents from a cloud provider

```swift
// The cloud provider to use (it may require authentication)
let provider: CloudProvider = .googleDrive

// The cloud provider's path (e.g. "/" for the root's folder)
let path = "/"

// An URL scheme that your app can handle.
let appURLScheme = "FilestackDemo"

filestack.folderList(provider: provider, path: path, pageToken: nil, appURLScheme: appURLScheme) { response in
    if let error = response.error {
        // Handle error
        return
    }

    if let contents = response.contents {
        // Contents received — do something with them.
        print("Received \(contents.count) entries.")
    }

    if let nextToken = response.nextToken {
    	 // More contents are available — to retrieve next page, pass this `nextToken` as a parameter in the `folderList` function.
    } else {
    	 // No more contents available — we are done.
    }
}
```

Please also make sure to add the following function to your `AppDelegate` to allow resuming any folder list request after authentication against a cloud provider. Again, the `appURLScheme` must be set to an URL scheme your app is registered to handle:

```swift
func application(_ app: UIApplication, open url: URL, options: [UIApplicationOpenURLOptionsKey : Any] = [:]) -> Bool {

    if url.scheme?.lowercased() == appURLScheme.lowercased() && url.host == "Filestack" {
        NotificationCenter.default.post(name: Filestack.resumeCloudRequestNotification, object: url)
    }
    
    // Your custom handling here.

    return true
}
```

### Storing contents from a cloud provider into a store location

```swift
// The cloud provider to use
let provider: CloudProvider = .googleDrive

// The cloud provider's path to a file
let path = "/some-large-image.jpg"

// The store options representing the store location, region, access, etc. for your file store.
let storeOptions = StorageOptions(location: .dropbox)

filestack.store(provider: provider, path: path, storeOptions: storeOptions) { (response) in
    if let error = response.error {
        // Handle error
        return
    }

    if let contents = response.contents {
        // Contents received describing the request's result.
    }
}
```

Please make sure to authenticate against the cloud provider first by using the `folderList` function before calling `store`.

### Notes

- Some of the functions above support additional optional parameters, consult the [API Reference](https://filestack.github.io/filestack-ios/Classes/Filestack.html) for more details.