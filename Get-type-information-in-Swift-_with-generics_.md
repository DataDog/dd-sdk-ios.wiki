### [Origin of this entry: PR #74](https://github.com/DataDog/dd-sdk-ios/pull/74#discussion_r406282718)

### _"Well, that's easy..."_

```swift
let metatype = type(of: variable)
```

### _"Generics? Why would it be different?"_

```swift
func metatypeName<T>(of variable: T) -> String {
  let metatype = type(of: variable)
  return "\(metatype)"
}

protocol ProtocolThatIHATE {}
struct StructThatILOVE: ProtocolThatIHATE {}

let variable: ProtocolThatIHATE = StructThatILOVE()
metatypeName(of: variable) // returns "ProtocolThatIHATE" ???!!?!
```

### _"Whot? Is `StructThatILOVE` ghosting me? 😱"_

```swift
func metatypeName<T>(of variable: T) -> String {
  let metatype = type(of: variable as Any) // casting to Any fixes the issue!
  return "\(metatype)"
}

metatypeName(of: variable) // returns "StructThatILOVE"! 🙌
```

### _...and they lived happily ever after._

***

### Open questions

1. Why does that happen really? 