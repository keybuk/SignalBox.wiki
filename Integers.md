Prev: [Swift on Raspberry Pi](Swift-on-Raspberry-Pi)

---

Swift's high-level dynamic-language-like syntax, combined with its type-inferencing, often leads to confusion for new developers when it's static-typed native code compilation underpinings shine through.

One such situation of particular interest to programming the Raspberry Pi hardware is Swift's treatment of integer types.

Swift has a large family of different integer types, covering a range of sizes, and both signed and unsigned variants:

 * `Int`
 * `Int8`
 * `Int16`
 * `Int32`
 * `Int64`
 * `UInt`
 * `UInt8`
 * `UInt16`
 * `UInt32`
 * `UInt64`

However, unlike other languages, Swift's strict type handling treats each integer type as a distinct type. This, along with some other differences in behavior, can cause confusion for new developers.

## Literals

Part of the confusion stems from a key difference between integer literals in Swift, and in other languages.

As we'd expect, we can initialize an integer from a literal:

```swift
let x: Int = 42
```

And we can initialize integers of different types from literals as well:

```swift
let y: UInt = 42
```

But initializing one integer from another of a different type fails:

```swift
let x: Int = 42
let y: UInt = x
🛑 Cannot convert value of type 'Int' to specfied type 'UInt'
```

If we're used to C-based languages, we would find it surprising that initializing from the literal worked, while the variable did not. In C the literal `42` has a type of `int`, so it's not obviously different from initializing from a variable of that same type.

In Swift, literals do not have a type.

In all of the above circumstances, the type was inferred by the context, so when initializing a `UInt` with `42`, for that statement, the literal `42` had the type `UInt`.

Of course, another confusion is that while they don't have a type, they do have an *inferred type* when no other information is given. And that inferred type is `Int`:

```swift
let x = 42 // Int
```

In general, this works because Swift can infer the correct type for the literal by what is being expected in that location. But it does cause gotchas in a few places when Swift has to fall back on inferring the tpe as `Int`.

The most common example is when a literal is required that would exceed the capacity of the `Int` type:

```swift
let x = 0x7fffffff
🛑 integer literal '4294967295' overflows when stored into 'Int'
```

The correct fix depends on the exact situation; where a variable is being initialized directly, usually the right fix is to simply provide the type of the variable:

```swift
let x: UInt = 0x7fffffff
```

But other circumstances occur when you're providing the literal to a function that has multiple overloads, Swift will default to inferring `Int`, even when there are larger capacity options available. In those situations we should *coerce* the value of the literal:

```swift
0x7fffffff as UInt
```

## Conversions

Since implicit conversions between integer types are not allowed, when we do need to convert integers from one type to another, we need to use explicit conversions.

The type-casting operator in Swift is `as`, but it only works on types within a hierarchy. The various integer types, while confirming to the same set of protocols, are not otherwise related to each other. Thus this operator cannot be used on variables; it's only available to coerce literals to a particular type.

Instead the correct way is by using the various constructors available on the integer types. Opening the library reference may surprise you by just many variations there are.

It's important to use the right one, which takes a little thought.

Remember that even the signed and unsigned types of the same size are considered distinct types in Swift.

### Direct conversion

Firstly lets consider the conversion from an `Int32` to an `Int`. This is the easiest example because we know that, at least for our platform. the two types are directly equivalent.

We can use the simplest constructor:

```swift
let fixedValue: Int32 = 42
let value = Int(fixedValue)
```

This constructor is available for all type conversions, however it has a literal trap for the unwary. If it is not possible to perform the conversion, the program will stop with a runtime error:

```swift
let largerValue: Int64 = Int64.max
let value = Int(largerValue)
🛑 Fatal error: Not enough bits to represent a signed value
```

So how do we safely perform integer conversions between types of different sizes?

Since any conversion between an integer of a larger size to a lesser one is a potentially lossy one, it actually depends on exactly what we want to preserve.

### Exact conversion

When the integer value itself matters most, we want to perform an exact conversion.

This is a conversion that succeeds when the value fits into the new integer type, or fails in a manner we can detect when it does not:

```swift
if let value = Int(exactly: largerValue) {
    // Fits
} else {
    // Does not fit
}
```

### Clamping conversion

When the scale of the conversion matters, and we want to still obey mathematical rules, a clamping conversion is the most appropriate.

Clamping conversions always succeed; when the value fits into the new integer type, the new type has the same mathematical value as the old. If the value does not fit, the new type has the largest or smallest possible value for it—as appropriate.

```swift
let largerValue: Int64 = Int64.max
let value = Int(clamping: largerValue) // == Int.max
```

### Truncating conversion

A similar type of conversion is a truncating one. These are used when the mathematical value of the integer isn't relevant, but the pattern of bits within it is.

As with a clamping conversion, a truncating conversion always succeeds, but with different rules.

When the value does not fit into the new integer type, only the least significant bits are retained:

```swift
let largerValue: Int16 = 0b1010111_11110101
let value = Int8(truncatingIfNeeded: largerValue) // == 0b11110101
```

When the value does fit, the new value is sign-extended if necessary to fill the new type:

```swift
let expandValue = Int16(truncatingIfNeeded: value) // == 0b11111111_11110101
```

This allows truncating conversions to be used to convert between signed and unsigned types, or the same or different sizes, and still retain the intended signedness of the result.

### Bit pattern conversion

The final type of conversion is a nuanced version of the truncating conversion.

Unlike the others, it is not defined in the `BinaryInteger` protocol, but is defined on each integer type directly.

It is the conversion between a signed and unsigned type of the same width, while retaining exactly the same bit pattern:

```swift
let signedValue = Int(bitPattern: unsignedValue)
```

This conversion can also be used as a way to initialize an integer from a literal bit pattern that would otherwise not fit due to the sign bit:

```swift
let largeConstant = Int(bitPattern: 0xffffffff)
``` 

In practice this has the same effect as a truncating conversion, since the type has the same size, however better documents the intent and makes the code cross-platform proof.

## Endianness

Endianness refers to the ordering of bytes in memory for larger values. For example, a 32-bit integer occupies 4 bytes in memory; to represent the number 0x02011A2B the four bytes 0x02, 0x01, 0x1A, and 0x2B have to be stored and there are two reasonable ways of doing so:

![Endianness](images/endianness.png)

When a number is stored *big-endian*, the most significant byte goes first in memory. This is the same way that we write decimal numbers, so it's pretty reasonable for humans to read.

When a nunber is stored *little-endian*, the least significant byte goes first. If you were to read the bytes individually, as a human, they would appear backwards.

There are all sorts of practical reasons for both orderings, and the most common for computer architectures is actually little-endian, while so-called "network byte order" is big-endian.

For the most part this is not anything you need to worry about since Swift handles the endianness of integers for you, and its truncating conversion constructors are not endian-specific in behavior.

The only time we have to care is when the local rules of the land are broken, for example when transmitting data over a network.

If we know that a value is in big-endian format, and we want it converted to our local endianness, there is a constructor for that:

```swift
let value = Int(bigEndian: networkValue)
```

On big-endian architectures, this would not change the value.

Likewise we can take a value in our local endianness, and convert it into big-endian format for another platform:

```swift
let networkValue = value.bigEndian
```

## Comparisons

Fortunately the rules on conversions are only necessary when storing values, and when performing mathematical operations on them.

For the common case of comparing values, like most languages, Swift allows comparison between integers of different types:

```swift
let signedValue: Int = 42
let unsignedValue: UInt = 1
x == y // true
```

## Overflow

Another trap to fall into with Swift is that its behavior on mathematical overflow is to produce a runtime error:

```swift
let value = Int.max
value + 1
🛑 Fatal error: Overflow
```

This is actually usually appropriate since overflow almost always ends up with undefined results.

If it's acceptable to be discarded, an alternate family of operators is provided: `&*`, `&+`, and `&-`.

## Shifting

Swift provides the common `<<` and `>>` shift operators, however the rules are a little different than in some languages, and these are known as *smart shift* operators.

The key difference is that a negative shift value results in the opposite shift being performed. The following are equivalent:

```swift
value << 2
value >> -2
```

The left shift operator always fills with zeros, so an overshift gives a result of zero. The right shift operator fils with the sign bit, so an overshift either gives a result of zero or -1 depending on whether the input was a positive or negative number.

Alternative *masking shift* operators `&<<` and `&>>` are also provided. These first bitmask the shift value into the appropriate range for the bit width, and then perform the shift as normal.

---

Next: [Pointers](Pointers)
