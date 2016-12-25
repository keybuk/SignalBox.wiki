Several of the peripherals inside the Raspberry Pi rely on clocks to provide accurate timing, or frequencies. Certain [GPIO](GPIO) pins have a clock as an alternate function, and hardware such as the [PWM](PWM), [PCM](PCM), and [DMA Engine](DMA) use clocks as a timing source.

Clocks allow us to generate consistent and accurate timing information, at a rate we determine. Programming a clock simply consists of setting the timing that we want, and starting or stopping the clock appropriately.

## Registers

Documentation for the clocks is covered in p105–108, and this gives the register locations for the General Purpose clocks that can be output to GPIO pins. Unfortunately this doesn't give us the registers for the PCM or PWM clocks, for those we have to read the errata, or the separate [BCM2835 Audio Clocks](https://www.scribd.com/doc/127599939/BCM2835-Audio-clocks) supplement.

| Clock | CTL Register Address | DIV Register Address |
| --- | --- | --- |
| GP0 | 0x7e101070 | 0x7e101074 |
| GP1* | 0x7e101078 | 0x7e10107c |
| GP2 | 0x7e101080 | 0x7e101084 |
| PCM | 0x7e101098 | 0x7e10109c |
| PWM | 0x7e1010a0 | 0x7e1010a4 |

\* Note: GP1 is possibly used for the Ethernet port, so not usable.

Each clock has two registers, one Control register, and one Divisor register. These are both 32-bit words consecutively in memory.

```swift
let peripheralBlockSize = 0x1000
let clockRegistersOffset = 0x101000

guard let clockRegisters = mmap(nil, peripheralBlockSize, PROT_READ | PROT_WRITE, MAP_SHARED, memFd, off_t(peripheralAddressBase + clockRegistersOffset)),
      gpioRegisters != MAP_FAILED else { fatalError("Couldn't mmap clock registers") }
      
let gp0CtlOffset = 0x70
let gp0DivOffset = 0x74

let gp0Ctl = clockRegisters.advanced(by: gp0CtlOffset).bindMemory(to: Int.self, capacity: 1)
let gp0Div = clockRegisters.advanced(by: gp0DivOffset).bindMemory(to: Int.self, capacity: 1)
```

## Clock Sources

The first thing we need to consider when programming a clock is the underlying timing source. There's little useful documentation on this, but the user community has discovered [the frequencies](http://raspberrypi.stackexchange.com/a/23277) of these by experiment:

| | Clock Source | Frequency |
| --- | --- | --- |
| 0, 8–15 | Ground | 0 Hz |
| 1 | Oscillator | 19.2 Mhz |
| 2 | testdebug0 | 0 Hz |
| 3 | testdebug1 | 0 Hz |
| 4 | PLLA | 0 Hz |
| 5 | PLLC* | 1,000 MHz |
| 6 | PLLD | 500 Mhz |
| 7 | HDMI auxiliary | 216 Mhz |

\* PLLC changes with overclock settings.

Ultimately this gives us two useful clock sources whose values we can rely on: the 19.2 Mhz oscillator, and the 500 Mhz PLLD (Phase-Locked Loop is a type of clock source).

As we'll see, the relatively wide spread of these will come in useful.

## Divisor and MASH

The divisor register consists of two values: an integer part, and a fractional part which is used depending on the value of the MASH part of the Control register.

For the most coarse control of our resulting clock frequency, we use the Integer Divisor. This applies directly to the frequency of the clock source, and is a 12-bit value with a maximum of 4,095, and a minimum of 1–5 depending on the MASH setting.

With PLLD the resulting range has a lower bound of 122 Khz, while with the oscillator it's a fraction under 4.7 Khz. Thus for the lower frequencies, the oscillator is the correct source to use; and for higher, PLLD is.

The fractional part comes in when we want to fine-tune the exact frequency, and cannot simply adjust the integer divisor.

For example if we wanted a clock of 2 Mhz, there are two ways to obtain it: we can use PLLD and an integer divisor of 250, giving us a resulting clock of exactly 2 Mhz; or we can use the oscillator and an integer divisor of 9, which gives us the close-but-not-quite rate of 2.13 Mhz. Obviously we would pick PLLD as the source, but for some values we don't have a choice.

Say instead we needed a clock of 220 Mhz, this is above the range possible with the oscillator, but there's no integer divisor that would work for PLLD either—the closest, 2, is 30 Mhz out!

This is where the fractional divisor and MASH control comes in. First, and importantly, the documentation is wrong. **The fractional divisor is 12-bits and has a range of 0–4095.** A fractional divisor value of 2,048 is equivalent to 0.5. To obtain the right value we can use the following:

> (SourceFrequency ÷ TargetFrequency - IntegerDivisor) × 4096

For our example:

> 500 ÷ 220 = 2.272727
> 
> 2.272727 - 2 = 0.272727
> 
> 0.272727 × 4096 = 1117

So our integer divisor would be 2, and our fractional divisor 1,117—giving us an average resulting frequency within 2 Khz of 220 Mhz; likely close enough for our needs.

Unfortunately this fractional divisor doesn't work by adjusting the clock frequency, it works by dropping certain pulses to achieve the intended range. This kind of dropping can be a problem where audio is concerned, since it produces the kinds of abberations that the human ear can detect, thus MASH noise-shaping is applied.

The MASH setting denotes how much noise-shaping, thus the higher the value, the more noise and jitter there is. A setting of zero results in the fractional part being ignored entirely.

Here is a corrected table from the datasheet:

| MASH | Min DIVI | Min Output Freq | Avg Output Freq | Max Output Freq |
| --- | --- | --- | --- | --- |
| 0 | 1 | source ÷ DIVI | source ÷ DIVI | source ÷ DIVI |
| 1 | 2 | source ÷ (DIVI + 1) | source ÷ (DIVI + DIVF ÷ 4096) | source ÷ (DIVI) |
| 2 | 3 | source ÷ (DIVI + 2) | source ÷ (DIVI + DIVF ÷ 4096) | source ÷ (DIVI - 1) |
| 3 | 5 | source ÷ (DIVI + 4) | source ÷ (DIVI + DIVF ÷ 4096) | source ÷ (DIVI - 3) |

In this case, since we need to use 2 as the integer divisor, only 1-level MASH is available to us which gives us a narrow range of jitter. Good for an internal timing source, bad for the human ear.

As you can see, it's important to select the appropriate clock source, integer divisor, MASH setting, and if necessary fractional divisor to achieve not just the desired frequency, but based on the intended use of the signal as well.

## Setting the Clock

First we need to stop any existing running clock, we do this by writing to the Control register with a zero bit in the Enable position. We can then wait for the clock's Busy status to clear.

```swift
gp0Ctl.pointee = 0x5a000000 | (gp0Ctl.pointee & ~(1 << 4))
while gp0Ctl.pointee & (1 << 7) != 0 { }
```

Note that we're careful to only remove the Enable bit, and not set other registers to zero. Many of the other bits cannot be changed while the Busy status is set, and if we did so by simply writing `0`, we could jam the clock. If that happens we can kill it by writing the Kill bit `1 << 5`.

Also note that we can't simply use `&=` either, because each write to the clock register has to have the value `5a` in the upper 8-bits as a "password".

With the clock no longer running, we are free to set the registers up. We can't do this at the same time we enable the clock though, so we set the source, MASH, integer, and fractional divisors up first.

```swift
let src = 6 // PLLD
let mash = 1
let divi = 2
let divf = 1117

gp0Ctl.pointee = 0x5a000000 | (mash << 9) | (src << 0)
gp0Div.pointee = 0x5a000000 | (divi << 12) | (divf << 0)
```

Again note the password, and that it's required for the divisor register as well.

Now we can enable the clock; for safety it's worth adding a small delay here for the above values to be read by the hardware before changing the register again. We use the platform library `usleep` function for this.

```swift
usleep(100)

gp0Ctl.pointee = 0x5a000000 | (gp0Ctl.pointee | (1 << 4))
while gp0Ctl.pointee & (1 << 7) == 0 { }
```

Also note again that we're careful to just change the enable flag and not alter the others. Once the clock's Busy status bit is set, we know that it's running.

That's all there is to it, now the clock can be used from whatever secondary hardware requires the timing signal.