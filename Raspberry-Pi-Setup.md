**Note: Swift 3.1 does not compile on Raspbian, even with the components from `stretch` documented here. I've switched to using Ubuntu MATE and the precompiled Swift builds for the time being.**

---

After downloading and writing the [Raspbian Jessie Lite](https://www.raspberrypi.org/downloads/raspbian/) image to an SD card, I make a few tweeks to the setup. These are my notes from the March 2017 version.

## Configuration

For emergency access to the Raspberry Pi, and access when I'm on the move, I enable the serial console:

```
echo enable_uart=1 | sudo tee /boot/config.txt
```

I also enable the SSH server, but restrict it to not allow access via passwords:

```
sudo sed -i -e '/PasswordAuthentication /{s/^#//;s/ yes/ no/}' /etc/ssh/sshd_config
sudo update-rc.d ssh enable
sudo invoke-rc.d ssh start
```

## Swap

The Raspberry Pi doesn't have much memory, so it's worth adding some extra swap space for big jobs like compiling a toolchain.

```
sudo fallocate -l 1G /var/tmp/swap
sudo mkswap /var/tmp/swap
sudo chmod 600 /var/tmp/swap
sudo swapon /var/tmp/swap
```

## Testing setup

A few packages in *jessie* are still too old to build Swift, so we'll get things set up so that we can install some packages from the *testing* (aka *stretch*) repository instead.

I've *pinned* it, so only the packages I choose will be installed from it. This is a useful APT trick to install individual packages from another repository, and keep them up-to-date with that repository, without updating your whole distribution.

```
sudo tee /etc/apt/sources.list.d/testing.list <<EOF
deb http://mirrordirector.raspbian.org/raspbian/ stretch main contrib non-free rpi
EOF
```
```
sudo tee /etc/apt/preferences.d/testing.pref <<EOF
Package: *
Pin: release a=testing
Pin-Priority: 450
EOF
```
```
sudo apt-get update
```

## Extra packages

There's a few extra packages it always pays to have installed:

```
sudo apt-get install git screen wiringpi
```
