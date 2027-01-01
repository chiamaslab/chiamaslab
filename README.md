# Tech projects, experiments, and art

## [ScheduleShuffler · on-call rotations](https://github.com/chiamaslab/ScheduleShuffler)

<a href="https://github.com/chiamaslab/ScheduleShuffler"><img align="right" width="17%" src="https://raw.githubusercontent.com/chiamaslab/ScheduleShuffler/main/docs/icon.svg" alt="Two calendar cards with shuffle arrows"></a>

I wrote the first version around 2009 to schedule fellows for call. I’d run several copies on my Mac and hope one found a workable schedule. Sometimes it took tens of millions of iterations. Now **ScheduleShuffler** runs entirely in your browser and often finds a solution in a few seconds.

Lock in who covers Thanksgiving, mark everyone’s days off, and set the minimum break between shifts. Choose how many shifts each person takes or let the app divide them as evenly as possible.

[**Build a schedule**](https://chiamaslab.github.io/ScheduleShuffler/) · [Request time off](https://chiamaslab.github.io/ScheduleShuffler/request.html) · [How the solver works](https://github.com/chiamaslab/ScheduleShuffler/blob/main/REVIEW.md)

<br clear="right">

## [FederFunk · Naturalist Edition](https://github.com/chiamaslab/federfunk)

<a href="https://github.com/chiamaslab/federfunk"><img align="right" src="https://raw.githubusercontent.com/chiamaslab/federfunk/main/docs/build/shelf.jpg" width="19%" alt="FederFunk’s Heard Today frame on a shelf by the window"></a>

**FederFunk** is a color E Ink picture frame that shows which birds and bats BirdNET-Go heard today. The more calls it detects from a species, the larger that species appears in the picture.

[**Browse 89 illustrations**](https://chiamaslab.github.io/federfunk-artwork/) · [Build guide](https://chiamaslab.github.io/federfunk/) · [Run locally](https://github.com/chiamaslab/federfunk/blob/main/naturalist/README.md#try-it) · [Art credits](https://github.com/chiamaslab/federfunk-artwork/blob/main/CREDITS.txt)

<br clear="right">

## [ESP32 ultrasonic microphone over Ethernet](https://github.com/chiamaslab/esp32-p4-audiomoth)

<a href="https://github.com/chiamaslab/esp32-p4-audiomoth"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/esp32-p4-audiomoth/main/docs/images/audiomoth.jpg" alt="AudioMoth USB microphone wired to the ESP32-P4 Ethernet board"></a>

An ESP32-P4 streams audio from an **AudioMoth** ultrasonic USB microphone over Ethernet. The same cable powers the board and carries the 256 kHz audio stream back to BirdNET-Go for bat call detection.

[**Hardware**](https://github.com/chiamaslab/esp32-p4-audiomoth#hardware-and-versions) · [Tests](https://github.com/chiamaslab/esp32-p4-audiomoth#recorded-validation-and-limits)

<br clear="right">

## [ReadBack · local dictation for macOS](https://github.com/chiamaslab/ReadBack)

<a href="https://github.com/chiamaslab/ReadBack"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/ReadBack/main/docs/readback-icon.png" alt="ReadBack’s teal app icon with a waveform above a list item"></a>

**ReadBack** turns spoken measurements, GPIO connections, expenses, or dated clinical events into rows of a table. It transcribes speech locally on a Mac.

Pause to check the rows, dictate a few more, then export the whole list as a CSV file.

[**Build on a Mac**](https://github.com/chiamaslab/ReadBack#try-it-on-a-mac) · [Dictation examples](https://github.com/chiamaslab/ReadBack#dictate-a-list) · [CSV export](https://github.com/chiamaslab/ReadBack#export-or-copy)

<br clear="right">

## [multi-room AirPlay 2 audio on Proxmox](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync)

<a href="https://github.com/chiamaslab/proxmox-airplay2-shairport-sync"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/proxmox-airplay2-shairport-sync/main/docs/images/three-zones.jpg" alt="AirPlay from a phone to the amp rack and ceiling speakers in the kitchen, living room, and pool area"></a>

One Proxmox server runs three **AirPlay 2 receivers**, one for each listening zone. Each zone has its own LXC container, USB sound card, stereo amplifier, and pair of ceiling speakers.

[**Build one zone**](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync/blob/main/docs/setup.md) · [Three-zone example](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync/blob/main/docs/original.md)

<br clear="right">

## [Shop32 · an ESP32 dimmer for 32 shop lights](https://github.com/chiamaslab/Shop32)

<a href="https://github.com/chiamaslab/Shop32"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/Shop32/main/docs/thumbnail.png" alt="KiCad render of Shop32 with two PWM modules and a narrow Ethernet controller on a DIN rail"></a>

**Shop32** is an ESP32 controller designed to dim up to 32 lights independently over Ethernet.

Two PCA9685 boards drive 32 optocouplers, one per light. Rev E is on hold. A planned bench test will compare the dimming range over short and long cables.

[**Board design**](https://github.com/chiamaslab/Shop32/tree/main/hardware/rev-e) · [Schematic](https://github.com/chiamaslab/Shop32/blob/main/docs/Schematic.pdf) · [Bench test](https://github.com/chiamaslab/Shop32/tree/main/bench)

<br clear="right">

## [nRF to HID · wireless SNES controller](https://github.com/chiamaslab/nrf_to_hid)

<a href="https://github.com/chiamaslab/nrf_to_hid"><img align="right" src="https://raw.githubusercontent.com/chiamaslab/nrf_to_hid/main/docs/snes-gamepad.jpg" width="19%" alt="SNES controller with an exposed circuit board, soldered wires and radio waves"></a>

A Seeed Studio XIAO nRF52840 fits inside an SNES controller and turns it into a Bluetooth gamepad.

It pairs as **SNES Gamepad 002** and sends an update only when a button or the directional pad changes state.

[**Arduino sketch**](https://github.com/chiamaslab/nrf_to_hid/blob/main/SNES_Gamepad/SNES_Gamepad.ino) · [Power test](https://github.com/chiamaslab/nrf_to_hid#power-test) · [Bench photos](https://github.com/chiamaslab/nrf_to_hid#debug-pads-and-probes) · [Changelog](https://github.com/chiamaslab/nrf_to_hid/blob/main/CHANGELOG.md)

<br clear="right">

## [railway puzzles in your browser](https://github.com/chiamaslab/OpenTrainyard)

<a href="https://github.com/chiamaslab/OpenTrainyard"><img align="right" src="https://raw.githubusercontent.com/chiamaslab/OpenTrainyard/main/apps/web/public/og-855d5c63.png" width="19%" alt="OpenTrainyard with a blue train rounding a bend"></a>

How do you get a purple train to the station when you only have a red one and a blue one?

In **OpenTrainyard**, you lay tracks and time the trains so they meet and mix colors. This browser game takes inspiration from Matt Rix’s Trainyard and includes 42 puzzles you can play offline.

[**Play this edition**](https://chiamaslab.github.io/opentrainyard-play/) · [Play micoloth’s OpenTrainyard](https://micoloth.github.io/OpenTrainyard/) · [Import the original puzzles](https://chiamaslab.github.io/opentrainyard-play/#import)

<br clear="right">

## [ESP32 cruise control](https://github.com/chiamaslab/cruise-control)

<a href="https://github.com/chiamaslab/cruise-control"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/chiamaslab/main/assets/cruise-control.svg" alt="Cruise control indicator with a green arrow pointing into a speedometer"></a>

This **ESP32 bench prototype** reads the analog cruise stalk from a 1996 Toyota Land Cruiser. The truck’s replacement GM LS V8 came with a digital engine computer roughly 20 years newer.

In the current design, a relay switches the computer’s input from the accelerator pedal to the board during cruise. The next question is whether the computer can handle cruise control directly while both pedal signals stay connected.

[**Pedal and relay diagram**](https://github.com/chiamaslab/cruise-control#how-the-pedal-signals-reach-the-engine-computer) · [How it holds speed](https://github.com/chiamaslab/cruise-control#how-cruise-control-holds-speed) · [Schematics](https://github.com/chiamaslab/cruise-control#schematics-and-board-layout) · [Future work](https://github.com/chiamaslab/cruise-control#keeping-the-pedal-connected)

<br clear="right">

## [Retrievarr · video downloads and conversion](https://github.com/chiamaslab/retrievarr)

<a href="https://github.com/chiamaslab/retrievarr"><img align="right" src="https://raw.githubusercontent.com/chiamaslab/retrievarr/main/static/logo.svg" width="19%" alt="Retrievarr’s golden retriever carrying a strip of film"></a>

**Retrievarr** lets you browse and download videos over a local network or VPN. The library can be a folder on the server or a mounted share from a NAS.

Download the original, a smaller MP4 for your phone, or just the audio. FFmpeg converts files as they download.

[**Quick start**](https://github.com/chiamaslab/retrievarr#quick-start) · [Screenshots](https://github.com/chiamaslab/retrievarr#download-options) · [Hardware acceleration](https://github.com/chiamaslab/retrievarr/blob/main/docs/configuration.md#hardware-acceleration)

<br clear="right">

## [coffee bean experiment](https://github.com/chiamaslab/CoffeeBeans)

<a href="https://github.com/chiamaslab/CoffeeBeans"><img align="right" src="https://raw.githubusercontent.com/chiamaslab/chiamaslab/main/assets/coffee-beans.png" width="19%" alt="Two white beans highlighted among 12 black and 12 white beans on the first draw"></a>

Can you predict the color of the last bean in the can?

**CoffeeBeans** lets you test your prediction one draw at a time. Draw two beans at random. If they match, put back a white bean. If they differ, put back a black one.

[**Run in your browser**](https://chiamaslab.github.io/CoffeeBeans/) · [Run locally](https://github.com/chiamaslab/CoffeeBeans#run) · [Python simulation](https://github.com/chiamaslab/CoffeeBeans/blob/main/simulation.py)

<br clear="right">

## Private projects

### [AntennaBridge · live TV in a browser](https://github.com/chiamaslab/AntennaBridge)

<a href="https://github.com/chiamaslab/AntennaBridge"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/chiamaslab/main/assets/antenna-bridge.svg" alt="A TV screen with a broadcast tower and green radio waves"></a>

**AntennaBridge** combines channels from several HDHomeRun tuners into one guide. Watch live TV in a browser at home or connect through WireGuard or Tailscale to watch the same channels from anywhere.

<br clear="right">

### [PoolControl ESP · pool and spa automation](https://github.com/chiamaslab/PoolControl-ESP)

<a href="https://github.com/chiamaslab/PoolControl-ESP"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/chiamaslab/main/assets/pool-control.svg" alt="Pool ladder dipping into blue and green waves under the sun"></a>

**PoolControl ESP** uses an ESP32-S3 to control pool and spa pumps, heating, and lights from a local web page.

The pool and spa have separate temperature settings. Start a timed swim and the controller returns to the standby temperature when the timer runs out.

<br clear="right">
