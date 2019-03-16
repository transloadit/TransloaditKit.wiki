# Transloadit
## Initialize 
Initialize your `Transloadit` object. It may be best to define this globally to avoid having to define multiple instances. 

`Objective-C`
```objc
Transloadit *transloadit = [[Transloadit alloc] init];
```

`Swift`
```swift
let transloadit: Transloadit = Transloadit()
```

## Delegate 
`Transloadit` communicates back via the `TransloaditDelegate`, so be sure to set the delegate of your `Transloadit`  object 

`Objective-C`
```objc
[transloadit setDelegate:self];
```

`Swift`
```swift
transloadit.delegate = self
```
