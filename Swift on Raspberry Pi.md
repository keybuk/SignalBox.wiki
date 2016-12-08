Here are my notes for getting a working Swift build environment on the Raspberry Pi. I've used the official Raspbian images as a starting point, rather than Xenial; unfortunately these are a little out of date, so we need some packages from the `testing` distribution.

## Testing setup

I started with the [Rasbian Jessie Lite](https://www.raspberrypi.org/downloads/raspbian/) image, to which I added the `testing` repository as an option. I've *pinned* it, so only the packages I choose will be installed from it.

```
$ sudo tee /etc/apt/sources.list.d/testing.list <<EOF
deb http://mirrordirector.raspbian.org/raspbian/ stretch main contrib non-free rpi
EOF
$ sudo tee /etc/apt/preferences.d/testing.pref <<EOF
Package: *
Pin: release a=testing
Pin-Priority: 450
EOF
$ sudo apt-get update
```

## Swift dependencies

Swift needs an up-to-date toolchain, which we can get from the `testing` distribution.

```
$ sudo apt-get install -t testing gcc6 clang lldb libtinfo5 libsqlite3-0 libedit2 libuuid1 libbsd0
```

Joe's builds also need a specific verison of libicu, which is older than that in testing, but we can grab this from Debian itself.

```
$ wget http://ftp.us.debian.org/debian/pool/main/i/icu/libicu55_55.1-7_armhf.deb
$ sudo dpkg -i libicu55_55.1-7_armhf.deb
```

## Installing Swift

I downloaded the [latest successful build](http://swift-arm.ddns.net/job/Swift-3.0-Pi3-ARM-Incremental/) from Joe Bell's Jenkins builder, and I unpacked it so that the files are under `/opt/swift`.

```
$ sudo mkdir -p /opt/swift
$ wget http://swift-arm.ddns.net/job/Swift-3.0-Pi3-ARM-Incremental/lastSuccessfulBuild/artifact/swift-3.0-2016-12-07-RPi23-ubuntu16.04.tar.gz
$ tar xf swift-3.0-2016-12-07-RPi23-ubuntu16.04.tar.gz 
$ sudo mv usr/* /opt/swift
$ rmdir usr
```

## Testing

We can now test it out.

```
$ export PATH=$PATH:/opt/swift/bin
$ swift --version
Swift version 3.0.1-dev (LLVM a922364e5b, Clang 968470f170, Swift 0cca6668a2)
Target: armv7--linux-gnueabihf
$ mkdir HelloWorld
$ cd HelloWorld
$ swift package init --type executable
Creating executable package: HelloWorld
Creating Package.swift
Creating .gitignore
Creating Sources/
Creating Sources/main.swift
Creating Tests/
$ cat > Sources/main.swift <<EOF
import Foundation
import Glibc

print("Hello, world!")
EOF
$ swift build
Compile Swift Module 'HelloWorld' (1 sources)
Linking ./.build/debug/HelloWorld
$ .build/debug/HelloWorld
Hello, world!
```

Unfortunately as of 2016-12-07, neither the included `lldb` or Swift REPL work