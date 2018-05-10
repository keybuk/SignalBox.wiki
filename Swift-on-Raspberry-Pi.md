Prev: [Raspberry Pi Setup](Raspberry-Pi-Setup)

---

Swift isn't natively ported to 32-bit Linux ARM, but there is an active community that attempts to make it work, with varying degrees of success.

I recommend using the sets of patches and build scripts from [uraimo's buildSwiftOnARM](https://github.com/uraimo/buildSwiftOnARM) repository. 

## Updating swig

The version of the `swig` tool that comes with *stretch* is, unluckily, one of a couple of minor versions that are known to not work with Swift.

Fortunately updating from Debian *unstable* is simple, by building from source:

```
wget http://http.debian.net/debian/pool/main/s/swig/swig_3.0.12-1.dsc \
     http://http.debian.net/debian/pool/main/s/swig/swig_3.0.12.orig.tar.gz \
     http://http.debian.net/debian/pool/main/s/swig/swig_3.0.12-1.debian.tar.xz
dpkg-source -x swig_3.0.12-1.dsc

sudo apt-get install bison debhelper dh-autoreconf default-jdk guile-2.0-dev libchicken-dev libperl-dev libpcre3-dev python-dev ruby ruby-dev tcl-dev tk-dev
(cd swig-3.0.12 && dpkg-buildpackage -uc -us)

sudo dpkg -i swig_3.0.12-1_armhf.deb swig3.0_3.0.12-1_armhf.deb
```

## Installing dependencies

The Swift build dependencies are documented in the [README](https://github.com/apple/swift/blob/master/README.md) of the main repository, and aside from swig above, are all of suitable versions:

```
sudo apt-get install cmake ninja-build clang python uuid-dev libicu-dev icu-devtools libbsd-dev libedit-dev libxml2-dev libsqlite3-dev swig libpython-dev libncurses5-dev pkg-config libblocksruntime-dev libcurl4-openssl-dev autoconf libtool systemtap-sdt-dev
```

## Checkout the build scripts

Since we'll be using the buildSwiftOnARM patches, we'll also use that as the top level of our build tree.

```
git clone https://github.com/uraimo/buildSwiftOnARM.git
cd buildSwiftOnARM
```

## Downloading the source

To checkout the Swift 4.1 release, we use the `swift-4.1-RELEASE` tag, we do this from the `buildSwiftOnARM` repository checked out above so that it's scripts work without modification.

```
git clone -b swift-4.1-RELEASE https://github.com/apple/swift.git
./swift/utils/update-checkout --clone --tag swift-4.1-RELEASE
```

## Patching the source

As mentioned above, Swift isn't quite natively ported to 32-bit Linux ARM, so we need to apply some patches in order to be able to build successfully.

The buildSwiftOnARM repository has a script for doing this, and ensuring the working trees are on the correct revisions:

```
./checkoutRelease.sh
```

## Building

Swift comes with a script that manages building all of the different components and dependencies in the correct order (and in some cases, rebuilding them again).

The following arguments are those currently recommended for the Raspberry Pi:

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
        --install-destdir=$(pwd)/install \
        --installable-package=$(pwd)/swift-4.1.tar.gz
```

This will create a `build/` sub-directory containing the intermediate build output, a tree under  `install/` containing the results, and a `swift-4.1.tar.gz` package file for installation.

## Installing

I like to install the Swift binaries underneath `/opt/swift`, with a tree for each version, rather than just unpacking it all into `/usr` each time.

This is especially good practice since once you get a working toolchain, you're going to want to keep that one around; never assume a new version is going to work as well.

```
sudo mkdir /opt/swift
sudo tar xzf swift-4-1.tar.gz -C /opt/swift
sudo mv /opt/swift/usr /opt/swift/4.1
sudo ln -sf /opt/swift/4.1/* /opt/swift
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
Creating README.md
Creating .gitignore
Creating Sources/
Creating Sources/HelloWorld/main.swift
Creating Tests/
```
```
swift build
```
```
Compile Swift Module 'HelloWorld' (1 sources)
Linking ./.build/debug/HelloWorld
```
```
swift run HelloWorld
```
```
Hello, world!
```

Unfortunately as of 3.0.2, the Swift REPL does not yet work on Linux ARM. `lldb` now does as of this version.