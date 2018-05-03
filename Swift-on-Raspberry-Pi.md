**Note: Swift 3.1 does not compile on Raspbian, even with the components from `stretch` documented here.
I've switched to using Ubuntu MATE and the precompiled Swift builds for the time being.**

---

The following instructions should get you a working Swift 3.0.2 build on a Raspberry Pi running the March 2017 version of [Raspbian Jessie Lite](https://www.raspberrypi.org/downloads/raspbian/).

I've not used any special scripts or repositories here, all of the following is just following the Swift [README](https://github.com/apple/swift/blob/master/README.md) with local tweaks where necessary.

## Installing dependencies

Swift needs an up-to-date toolchain, which we can get from the *testing* distribution we've pinned by passing the `-t testing` option to `apt-get install`.

We also need to update a few library packages along with the toolchain to ensure we end up with consistent versions loaded into executables.

```
sudo apt-get install -t testing gcc-6 cmake ninja-build clang libncurses5-dev libcurl3 libcurl3-gnutls libldap-2.4-2 libgnutls-openssl27 librtmp1
```

And once they're installed, we can take care of the rest of the dependencies from the ordinary *jessie* distribution:

```
sudo apt-get install uuid-dev libicu-dev icu-devtools libbsd-dev libedit-dev libxml2-dev libsqlite3-dev swig libpython-dev libblocksruntime-dev libcurl4-openssl-dev autoconf libtool systemtap-sdt-dev libkqueue-dev
```

## Downloading the source

Since we're wanting Swift 3.0.x, we use the `swift-3.0-branch`. There's several repositories so it's worth creating a single parent directory to put them all in. 

```
mkdir swift-source
cd swift-source
git clone -b swift-3.0-branch https://github.com/apple/swift.git
./swift/utils/update-checkout --clone --branch swift-3.0-branch
```

*3.1: replace `--branch` with `--scheme`*

As of writing this document, `swift-3.0-branch` is at the 3.0.2 release point (`03606ecb`), and doesn't quite compile "out of the box" on Linux ARM. We need to apply a few patches. Fortunately all but one of them are already committed to later versions of swift, and the last one can be applied from its GitHub pull request:

```
git -C llvm cherry-pick 84c33c6c9
git -C swift cherry-pick 09cbffb3e4
git -C swift-corelibs-libdispatch cherry-pick b81c4c2
git -C swift-corelibs-foundation cherry-pick 705aa96
```
```
curl -L https://github.com/apple/swift-corelibs-foundation/pull/603.patch | git -C swift-corelibs-foundation am
```

*3.1: the llvm cherry-pick is still required, and the first two parts of the 603 patch are required*

*3.1: git -C swift cherry-pick 2615a366*

## Building

Building Swift is now as simple as running the supplied script; the following command seems to be the current best working method for Linux ARM:

```
./swift/utils/build-script \
        --build-subdir out_linux \
        -R \
        --lldb \
        --llbuild \
        --xctest \
        --swiftpm \
        --foundation \
        --libdispatch \
        -- \
        --install-libdispatch \
        --install-foundation \
        --install-swift \
        --install-lldb \
        --install-llbuild \
        --install-xctest \
        --install-swiftpm \
        --install-prefix=/usr \
        '--swift-install-components=autolink-driver;compiler;clang-builtin-headers;stdlib;swift-remote-mirror;sdk-overlay;dev' \
        --build-swift-static-stdlib \
        --build-swift-static-sdk-overlay \
        --skip-test-lldb \
        --install-destdir=$(pwd)/install \
        --installable-package=$(pwd)/swift.tar.gz \
        --verbose-build
```

This will create a tree under `install/` containing the build output, and a `swift.tar.gz` package file.

## Fixing Dispatch

Unfortunately that's not quite all, at the moment the Dispatch library doesn't get installed correctly, so we need to do a few manual clean-ups and tweaks:

```
mv install/usr/lib/swift/linux/armv7l/* install/usr/lib/swift/linux/armv7
rmdir install/usr/lib/swift/linux/armv7l
tar czf swift.tar.gz -C install usr
```

## Installing

I like to install the Swift binaries underneath `/opt/swift`, with a tree for each version, rather than just unpacking it all into `/usr` each time.

```
sudo mkdir /opt/swift
sudo tar xzf swift.tar.gz -C /opt/swift
sudo mv /opt/swift/usr /opt/swift/swift-3.0.2-03606ecb
sudo ln -sf /opt/swift/swift-3.0.2-03606ecb/* /opt/swift
```

## Testing

We can now test it out.

```
export PATH=$PATH:/opt/swift/bin
swift --version
```
```
Swift version 3.0.1-dev (LLVM a922364e5b, Clang 968470f170, Swift 0cca6668a2)
Target: armv7--linux-gnueabihf
```
```
mkdir HelloWorld
cd HelloWorld
swift package init --type executable
```
```
Creating executable package: HelloWorld
Creating Package.swift
Creating .gitignore
Creating Sources/
Creating Sources/main.swift
Creating Tests/
```
```
cat > Sources/main.swift <<EOF
import Foundation
import Glibc

print("Hello, world!")
EOF
```
```
swift build
```
```
Compile Swift Module 'HelloWorld' (1 sources)
Linking ./.build/debug/HelloWorld
```
```
.build/debug/HelloWorld
```
```
Hello, world!
```

Unfortunately as of 3.0.2, the Swift REPL does not yet work on Linux ARM. `lldb` now does as of this version.