
## Swift pointers

### Memory barriers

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

#### A hammer in case we find a nail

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