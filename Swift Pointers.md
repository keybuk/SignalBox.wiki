You'd be forgiven, at first glance, for believing that Swift doesn't have any concept of pointers, what with its value types, reference types, and optionals. But in practice it actually has an entire collection of types for working with them.

Indeed when people first encounter this collection, they can be overwhelmed by the API surface; but a little study reveals just how expressive this allows the language to be, while retaining the readability Swift is known for.

## From pointers to types

### UnsafeMutableRawPointer and UnsafeRawPointer

Our first encounter [when dealing with hardware](Accessing-IO-Peripherals-from-Swift) will be with the `UnsafeMutableRawPointer` type; *mutable* means that we can change the values pointed to, while *raw* means that Swift doesn't know the type of the values pointed at.

The difference between the two types is that the non-mutable variation is missing the methods to change the values.

One of the most basic things we can do with a pointer is *advance* it. This returns a new pointer that is further ahead in memory by an amount of *strides* given. For a raw pointer, the stride is always in single bytes, so this is a great way to advance from the base of a register mapping to a specific register offset given in the datasheet.

```swift
let pwmFifoOffset = 0x18

let pwmFifoPointer = pwmRegisters.advanced(by: pwmFifoOffset)
```

There's all sorts of operations we can do to pointers, such as copying, initializing, loading, and storing equivalently untyped memory; but we rarely need to worry about such things directly.

Instead the best operation we can do is to make an assumption about the type of memory that a pointer is bound to, and then continue to operate on it as an `UnsafeMutablePointer<T>` or `UnsafePointer<T>` instead.
For example we know from the datasheet that the PWM Fifo Register is a 32-bit value, so we can change that to a typed pointer:

```swift
let pwmFifo = pwmFifoPointer.assumingMemoryBound(to: UInt32.self)
```

Note one of Swift's little quirks; `UInt32` on its own is a type identifier, and as such is only valid where a type can be specified such as in a variable declaration. To pass the type as a value, we instead use the `UInt32.self` syntax.

Assuming is the correct operation here because the memory comes to us externally; binding directly would re-initialize it and we don't want that.

### UnsafeMutablePointer<T> and UnsafePointer<T>

Typed pointers are easier to work with than raw pointers because they know the correct memory layout of the underlying bytes, and can load and store directly from Swift's native types through the `.pointee` member:

```swift
// Read the current status.
let status = pwmStatus.pointee

// Write to the FIFO.
pwmFifo.pointee = 0b11110000
```

We can advance these pointers as well, except now they advance by the *stride* of the underlying type. For example advancing a UInt32-typed pointer by 1 will advance it by 4 bytes.

```
let pwmData1 = pwmRange1.advanced(by: 1)
```

Direct iteration can also be performed through the `.successor()` member, and we can even subscript them:

```swift
gpioPinOutputSet[1].pointee = 0b00001000
```

Note that they are not iterable since the memory bounds are not known, and we must take care to never exceed the bounds.

### Pointer equivalency

Any method that accepts an `UnsafePointer<T>` can be passed either a mutable or immutable pointer of the same type.

## From types to pointers

We don't want to deal with pointers unless we have to, so for most purposes, our programs will use Swift's ordinary value and reference types. We'll convert them once we're ready to interface with hardware.

The simplest way is simply to always use a pointer for the hardware-side, and use ordinary assignment to copy the value into it:

```swift
pwmFifo.pointee = valueForFifo
```

But sometimes we need a pointer to the actual Swift value.

### withUnsafePointer() and withUnsafeMutablePointer()

In Swift there is an equivalency between a pointer, and an `inout` function parameter, and the standard library provides a couple of global methods to take advantage of this.

We can obtain a typed pointer, either mutable or not, to the underlying value type:

```swift
var value = 0x02011a2b

withUnsafeMutablePointer(to: &value) {
    valuePtr in
    valuePtr.pointee |= 0x70000000
}

// value now has value 0x72011a2b
```

Or we can obtain a raw pointer to the underlying bytes:

```swift
withUnsafeMutableBytes(of: &value) {
    bytes in
    bytes[0] |= 0xf0
}

// value now has value 0x72011afb
```

If that last value surprised you, the section below on endianness is worth a read. The above illustrates the difference between the two sets of methods, just as with memory access, one is typed and the other is not.

### UnsafeMutableRawBufferPointer and UnsafeRawBufferPointer

When we access the bytes of an existing value, we don't receive a direct UnsafeRawPointer, instead we receive an UnsafeRawBufferPointer. The difference between the two is key: a buffer pointer knows how much data there is at the address, and knows that the pointer is to something held in another value.

The first means that we can treat the buffer largely as a collection of bytes, it allows iteration, enumeration, subscripting, etc. In the example above, we use a subscript to change the value of one of the bytes making up the integer.

The second means we can't just directly screw around with reassigning the type, there's no `.pointee` as with raw pointers, but there's also no `.assumingMemoryBound(to:)` or `.advanced(by:)` either.

This is because of terms like strict-aliasing, type-punning, etc. that it's best to not try and understand too deeply. Simply put, an address of memory can only have one type of object at one time. It's not legal to take a pointer to a UInt32, and attempt to treat it as a pointer to a UInt16; it's even illegal in C, and hasn't stopped anyone trying for years there either.

The correct way to do that always involves a copy, and in Swift doesn't even require mucking around with pointers:

```swift
let partOfValue = UInt16(truncatingBitPattern: value)
```

### Data.withUnsafeBytes

You'll recall in the example code for reading the device-tree ranges file that we used the `Data` struct to read from the file, but we used its own `withUnsafeBytes` member and typed it, rather than the global function.

A little bit of mental squinting will realise that if we'd just used `withUnsafeBytes(of:)` we would have been given the bytes of the structure itself, rather than the contents of the file that it wraps. Since `Data` knows we will likely want the raw bytes, it provides that to us through its members.

And since it knows the data might be typed, and provides byte-at-a-time access through its own direct methods and properties, it doesn't just limit us to a byte at a time this way, thus we can obtain a pointer of whatever type we like.

## Endianness

Endianness refers to the ordering of bytes in memory for larger values. For example, a 32-bit integer occupies 4 bytes in memory; to represent the number 0x02011A2B the four bytes 0x02, 0x01, 0x1A, and 0x2B have to be stored and there are two reasonable ways of doing so:

![Endianness](images/endianness.png)

When a number is stored *big-endian*, the most significant byte goes first in memory. This is the same way that we write decimal numbers, so it's pretty reasonable for humans to read.

When a nunber is stored *little-endian*, the least significant byte goes first. If you were to read the bytes individually, as a human, they would appear backwards.

There are all sorts of practical reasons for both orderings, so you're likely to encounter both in practice. But also, by using typed pointers, Swift takes care of dealing with it for us most of the time.

The only time we have to care is when the local rules of the land are broken; for example the Raspberry Pi is usually little-endian, but Linux stores device tree files in big-endian format anyway. For those moments, we can use `.byteSwapped` to tell Swift that its assumptions are wrong, and get the right value.

Conversely if we have a value we know to be correct, but we need to obtain a big-endian equivalent, we can use `.bigEndian` to flip the bytes around.

## Memory barriers

Usually at this point somebody comes along to say that Swift is unsuitable for systems programming because it doesn't have a well-defined memory model; words like Rust are usually bandied about.

In part this is certainly true as a statement; for our purposes, the following code demonstrates one problem:

```swift
let a = thing.pointee
let b = thing.pointee
```

The Swift compiler provides no explicit guarantees about exactly what machine code will result from those two statements. For example whether two memory reads will be assigned to two values, or whether one memory read will be simply copied twice. Even in the case of two reads and two values, the compiler doesn't guarantee *which order* they might happen in.

Ordering between different reads has the same lack of guarantee:

```swift
let a = thing1.pointee
let b = thing2.pointee
```

Usually this isn't an issue, firstly because while it doesn't "guarantee" anything, the compiler tends to behave reasonably rationally in most cases. And secondly, because when you're dealing entirely with your own code, you don't usually change things under yourself.

Sadly when you're dealing with hardware, things aren't quite that simple. But forget worrying about the language, even the hardware doesn't provide any guarantees! On p7 of the datasheet, it explains that the hardware interface can return those values out of order all by itself, even in the presence of a programming language with a well-defined memory model.

In practice other hardware issues tend to come up first, especially when dealing with multiple peripherals. We frequently need to introduce arbitrary delays into the code after writing a command to one peripheral, before the next, simply for it to perform the operation we asked.

These delays happen to also introduce rationale compiler behavior, since they look like function calls.

### A hammer in case we find a nail

I've not had any cause to need this yet, but since Swift can be freely linked to C code, we have a useful solution to such issues if they ever occur.

We can export a `MemoryBarrier()` function from C into Swift, wrapping a compiler primitive available to the C compiler, and then use that:

```
$ cat > mb.h <<EOF
static void MemoryBarrier(void) {
    __sync_synchronize()
}
EOF
$ cat > MyCode.h <<EOF
// Won't compile, but demonstrates the point.
let a = thing1.pointee
MemoryBarrier()
let b = thing2.pointee
EOF 
$ swiftc -import-objc-header mb.h MyCode.swift
```