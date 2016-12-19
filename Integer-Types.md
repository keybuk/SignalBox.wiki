Another common source of surprise to those coming to Swift is it's treatment of integer types, especially if you've come from the free-for-all of C, or been fooled by all of the dynamic-language-like type-inferency goodness of Swift in general.

Swift does not like arbitrarily treating all integer types as the same, and considers them very distinct types.

## Picking the correct type

When reading through the Raspberry Pi data sheets, it's pretty clear that all hardware registers are handled as 32-bit words. These words are going to be used as bit fields, structure fields, values, and addresses. But what type should we use to reference them? Swift provides us four:

 * Int
 * UInt
 * Int32
 * UInt32

And we mentioned above, once we pick a type, we cannot arbitrarily convert it between the different types. Now it might be tempting to pick the fixed-width types, and even the unsigned type, but I'm going to argue that the correct type to use is `Int`.

### Fixed width types

Picking a fixed-width type feels like "premature porting." Yes it's true that the registers are 32-bits wide,, but on the ARM microprocessor in the Raspberry Pi, integers and pointers are also 32-bits wide.

We simply don't have a 64-bit Pi to read the datasheet from, but we can make some guesses. That 64-bit processor will be almost certainly using 64-bit memory addresses, which means those registers would need to be 64-bits wide to fit them. But if we premature ported and declared them as `Int32` they wouldn't work anymore, while `Int` might just work fine.

Since on our platform `Int` is the correct width, we should just use that. Porting can come later, if it ever becomes necessary.

### Signed types

The difference between the signed `Int` type, and the unsigned `UInt` type is just that; one allows negative numbers, and the other does not. Otherwise they are the same width, and have the same stride and alignment.

This matters when we store numerical values and want to be able to perform mathematical operations on them. The `Int` type will overflow earlier than the `UInt` type, and thus won't be able to store as wide range of values.

But when we're not doing that kind of thing, the distinction doesn't matter, since both types can store the same number of distinct values—it's just the mathematical range that differs.

We can still set the 31st bit of an `Int`, the difference is just that should be use it mathematically, it will be interpreted as a negative number.

Since we're storing addresses, bit fields, structures, etc. and even distinct values, none of these need mathematical operations performed, thus `Int` will work just as well.

### Int as a fallback type

The final argument for why `Int` is better is simply the following:

```swift
let someValue = 1 << 4
```

With the lack of further typing, Swift will infer this value to be of `Int` type. Since integer types are not directly compatible, we would then be unable to use that constant without continual casting, re-interpreting, truncating, etc. And that would leave us very prone to bugs.

But just using `Int`, we can avoid all of these.

## Integer conversions

Swift has no formal generic cast syntax. So how do we convert between integer types in Swift?

### Type-casting

The type-casting operator in Swift is `as`, but it only works on related types; ie. those that derive from each other. We cannot use it to cast one integer type to another, because in Swift, they are unrelated types.

We can use it in its purest form to coerce the value of a literal:

```swift
let someValue = 0x80 as UInt
```

This is rarely necessary since literals have no defined type, it's inferred by their use, and in the above example we *should* have just declared the intended type of the variable to begin with.

### Constructors

The correct way is by using the various constructors on the integer types; opening the library reference may surprise you by just how many variations there are.

It's important though to use the right one, which takes a little thought.

Firstly lets consider the conversion from a `UInt32` to a `UInt`, this is the easiest example because we know that the two types are directly equivalent. We can use the simplest constructor:

```swift
let unsignedValue = UInt(unsignedFixedValue)
```

What if the types aren't directly equivalent, e.g. from a `UInt64` into a `UInt`?. We can't do the above, we'll end up with a runtime error if the value is too large. We have two options, the first is to use a failing initializer that can check whether or not the value fits:

```swift
if let unsignedValue = UInt(exactly: largerFixedValue) {
    // Fits
} else {
    // Does not fit
}
```

Our second option is to declare that we don't care if the value is too large, and we understand that it will be truncated to fit following the pattern of bits, not mathematical rules:

```swift
let unsignedValue = UInt(truncatingBitPattern: largerFixedValue)
```

The rules for converting from an unsigned type to a signed one also follow the same pattern as for fixed to platform-specific widths. The compiler treats signed types as one bit shorter than unsigned for the purposes of conversion.

This means that the following code is dangerous; you are declaring that you know the value of the unsigned type will fit into the signed type; if it's larger, this will produce a runtime error.

```swift
// 🛑 Dangerous, do not do this!
let signedValue = Int(unsignedValue)
```

Instead use the same patterns, for example if the numeric value is important to you:

```swift
if let signedValue = Int(exactly: unsignedValue) {
    // Fits
} else {
    // Does not fit
}
```

Or if the bit pattern is important, and you understand that these values will be numerically different:

```swift
let signedValue = Int(bitPattern: unsignedValue)
```

This last form is also most useful for when initializing constants with values that would not fit in the plain integer type. When you write `0xffffffff` in your code, the Swift compiler doesn't know if you are writing a numeric value or a bit pattern, so will fail with a compile-time error if you try and assign that to an Integer variable. We can fix that by using the above form:

```swift
let largeConstant = Int(bitPattern: 0xffffffff)
``` 

Bit-wise operations such as shifting, inversion, etc. all work on `Int` without conversion since the compiler can assume you're working on a bit pattern, rather than a numeric value.

### Multiple conversions

In some cases it might be necessary to perform multiple conversions to get the type you want. The most vexing example of this is getting from a `UInt32` bit pattern to an `Int`, for which there is no direct constructor.

We have to first convert the fixed-width part to a platform-specific width, and then remove the sign. This preserves the bit pattern:

```swift
let signedValue = Int(bitPattern: UInt(unsignedFixedValue))
```

## Endianness

Endianness refers to the ordering of bytes in memory for larger values. For example, a 32-bit integer occupies 4 bytes in memory; to represent the number 0x02011A2B the four bytes 0x02, 0x01, 0x1A, and 0x2B have to be stored and there are two reasonable ways of doing so:

![Endianness](images/endianness.png)

When a number is stored *big-endian*, the most significant byte goes first in memory. This is the same way that we write decimal numbers, so it's pretty reasonable for humans to read.

When a nunber is stored *little-endian*, the least significant byte goes first. If you were to read the bytes individually, as a human, they would appear backwards.

There are all sorts of practical reasons for both orderings, so you're likely to encounter both in practice. But also, by using typed pointers, Swift takes care of dealing with it for us most of the time.

The only time we have to care is when the local rules of the land are broken; for example the Raspberry Pi is usually little-endian, but Linux stores device tree files in big-endian format anyway. For those moments, we can use `.byteSwapped` to tell Swift that its assumptions are wrong, and get the right value.

Conversely if we have a value we know to be correct, but we need to obtain a big-endian equivalent, we can use `.bigEndian` to flip the bytes around.
