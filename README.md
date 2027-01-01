# my random tech projects and hopefully some art

## [ScheduleShuffler · on-call schedules for medical staff](https://github.com/chiamaslab/ScheduleShuffler)

<a href="https://chiamaslab.github.io/ScheduleShuffler/"><img align="right" width="17%" src="https://raw.githubusercontent.com/chiamaslab/ScheduleShuffler/main/docs/icon.svg" alt="Two calendar cards with shuffle arrows"></a>

I wrote **ScheduleShuffler** around 2009 to schedule call for GI fellows. Later I used it in private practice.

Each shift was a card. I used to run several copies on my Mac and hope one found a shuffle that worked. Now you can lock in who takes Christmas, add everyone’s days off and have the browser work out how far apart it can space the shifts.

[**Build a schedule**](https://chiamaslab.github.io/ScheduleShuffler/) · [Request time off](https://chiamaslab.github.io/ScheduleShuffler/request.html) · [How the solver works](https://github.com/chiamaslab/ScheduleShuffler/blob/main/REVIEW.md)

<br clear="right">

## [ReadBack · local dictation for macOS](https://github.com/chiamaslab/ReadBack)

<a href="https://github.com/chiamaslab/ReadBack"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/ReadBack/main/docs/readback-icon.png" alt="ReadBack’s teal app icon with a waveform above a list item"></a>

I built **ReadBack** so I can call out measurements or GPIO connections while my hands are busy.

It transcribes on my Mac. I can stop, check the rows, dictate a few more, then export the whole list as one CSV. It also handles expenses and dated clinical timelines.

[**Build on a Mac**](https://github.com/chiamaslab/ReadBack#try-it-on-a-mac) · [Dictation examples](https://github.com/chiamaslab/ReadBack#dictate-a-list) · [CSV export](https://github.com/chiamaslab/ReadBack#export-or-copy)

<br clear="right">

## [Shop32 · an ESP32 dimmer for 32 shop lights](https://github.com/chiamaslab/Shop32)

<a href="https://github.com/chiamaslab/Shop32"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/Shop32/main/docs/thumbnail.png" alt="KiCad render of Shop32 with two PWM modules and a narrow Ethernet controller on a DIN rail"></a>

I’ve got 28 lights in my shop. I’m designing **Shop32** to dim each one independently over Ethernet, with four channels to spare.

Two PCA9685 boards drive 32 optocouplers. Rev E is on hold while I check how one channel dims over a long cable.

[**Board design**](https://github.com/chiamaslab/Shop32/tree/main/hardware/rev-e) · [Schematic](https://github.com/chiamaslab/Shop32/blob/main/docs/Schematic.pdf) · [Bench test](https://github.com/chiamaslab/Shop32/tree/main/bench)

<br clear="right">

## [PoolControl ESP · pool and spa automation](https://github.com/chiamaslab/PoolControl-ESP)

<a href="https://github.com/chiamaslab/PoolControl-ESP"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/chiamaslab/main/assets/pool-control.svg" alt="Pool ladder dipping into blue and green waves under the sun"></a>

I built **PoolControl ESP** around an ESP32-S3 to manage pool and spa pumps, heat and lights from a local web page.

The pool and spa each have their own temperature settings. I can start a timed swim and the controller switches back to the standby temperature when the timer runs out.

*Private repository*

<br clear="right">

## [federfunk naturalist edition](https://github.com/chiamaslab/federfunk)

<a href="https://github.com/chiamaslab/federfunk"><img align="right" src="https://raw.githubusercontent.com/chiamaslab/federfunk/main/docs/build/shelf.jpg" width="19%" alt="FederFunk’s Heard Today frame on a shelf by the window"></a>

I built a picture frame that shows me the birds that visited today.

BirdNET-Go identifies birds by their calls. My version of **FederFunk** draws them on color E Ink. Birds (and bats) are sized by their number of calls.

[**Build guide**](https://chiamaslab.github.io/federfunk/) · [Demo](https://github.com/chiamaslab/federfunk/blob/main/naturalist/README.md#try-it) · [89 illustrations](https://chiamaslab.github.io/federfunk-artwork/) · [Art credits](https://github.com/chiamaslab/federfunk-artwork)

<br clear="right">

## [ethernet ESP32 ultrasonic microphone](https://github.com/chiamaslab/esp32-p4-audiomoth)

<a href="https://github.com/chiamaslab/esp32-p4-audiomoth"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/esp32-p4-audiomoth/main/docs/images/audiomoth.jpg" alt="AudioMoth USB microphone wired to the ESP32-P4 Ethernet board"></a>

I use an ESP32-P4 to put an **AudioMoth** ultrasonic USB microphone on my network.

One Ethernet cable carries power out and audio streams back; BirdNET-Go analyzes a 256 kHz stream for bat calls.

[**Hardware**](https://github.com/chiamaslab/esp32-p4-audiomoth#hardware-and-versions) · [Tests](https://github.com/chiamaslab/esp32-p4-audiomoth#recorded-validation-and-limits)

<br clear="right">

## [ESP32 cruise control](https://github.com/chiamaslab/cruise-control)

<a href="https://github.com/chiamaslab/cruise-control"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/chiamaslab/main/assets/cruise-control.svg" alt="Cruise control indicator with a green arrow pointing into a speedometer"></a>

I’m working on an **ESP32 cruise control** bench prototype for a Toyota Land Cruiser. One relay selects which signals reach the engine computer. They come from the pedal in manual mode and from the board when cruise is engaged.

[**Pedal and relay diagram**](https://github.com/chiamaslab/cruise-control#how-the-pedal-signals-reach-the-engine-computer) · [How it holds speed](https://github.com/chiamaslab/cruise-control#how-cruise-control-holds-speed) · [Schematics](https://github.com/chiamaslab/cruise-control#schematics-and-board-layout)

<br clear="right">

## [nRF to HID · wireless SNES controller](https://github.com/chiamaslab/nrf_to_hid)

<a href="https://github.com/chiamaslab/nrf_to_hid"><img align="right" src="https://raw.githubusercontent.com/chiamaslab/nrf_to_hid/main/docs/snes-gamepad.jpg" width="19%" alt="SNES controller with an exposed circuit board, soldered wires and radio waves"></a>

I put a Seeed Studio XIAO nRF52840 inside an SNES controller to make it wireless.

It pairs over Bluetooth as **SNES Gamepad 002**. I switched from sending reports continuously to sending one when I press a button, change direction or let go.

[**Arduino sketch**](https://github.com/chiamaslab/nrf_to_hid/blob/main/SNES_Gamepad/SNES_Gamepad.ino) · [Power test](https://github.com/chiamaslab/nrf_to_hid#power-test) · [Bench photos](https://github.com/chiamaslab/nrf_to_hid#debug-pads-and-probes) · [Changelog](https://github.com/chiamaslab/nrf_to_hid/blob/main/CHANGELOG.md)

<br clear="right">

## [multi-room AirPlay 2 audio on Proxmox](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync)

<a href="https://github.com/chiamaslab/proxmox-airplay2-shairport-sync"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/proxmox-airplay2-shairport-sync/main/docs/images/three-zones.jpg" alt="AirPlay from a phone to the amp rack and ceiling speakers in the kitchen, living room, and pool area"></a>

I run three **AirPlay 2 receivers** on one Proxmox server.

Each zone gets its own LXC container, USB sound card, stereo amp, and pair of ceiling speakers.

[**Build one zone**](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync/blob/main/docs/setup.md) · [My three-zone configuration](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync/blob/main/docs/original.md)

<br clear="right">

## [AntennaBridge · live TV in a browser](https://github.com/chiamaslab/AntennaBridge)

<a href="https://github.com/chiamaslab/AntennaBridge"><img align="right" width="19%" src="https://raw.githubusercontent.com/chiamaslab/chiamaslab/main/assets/antenna-bridge.svg" alt="A TV screen with a broadcast tower and green radio waves"></a>

I’m building **AntennaBridge** so I can browse channels from several HDHomeRun tuners in one guide and watch live TV in my browser.

A small computer can sit where the antenna gets the best reception. A second computer can handle the video conversion.

*Private repository*

<br clear="right">

## [video downloads from my NAS](https://github.com/chiamaslab/retrievarr)

<a href="https://github.com/chiamaslab/retrievarr"><img align="right" src="https://raw.githubusercontent.com/chiamaslab/retrievarr/main/static/logo.svg" width="19%" alt="Retrievarr’s golden retriever carrying a strip of film"></a>

I built **Retrievarr** to grab videos from my NAS without having to convert them ahead of time.

From my browser I can download the original, make a smaller MP4 for my phone, or take just the audio. FFmpeg converts the file as it downloads.

[**Quick start**](https://github.com/chiamaslab/retrievarr#quick-start) · [Screenshots](https://github.com/chiamaslab/retrievarr#download-options) · [Hardware acceleration](https://github.com/chiamaslab/retrievarr/blob/main/docs/configuration.md#hardware-acceleration)

<br clear="right">

## [railway puzzles in your browser](https://github.com/chiamaslab/OpenTrainyard)

<a href="https://github.com/chiamaslab/OpenTrainyard"><img align="right" src="https://raw.githubusercontent.com/chiamaslab/OpenTrainyard/main/apps/web/public/og-855d5c63.png" width="19%" alt="OpenTrainyard with a blue train rounding a bend"></a>

How do you get a purple train to the station when you only have a red one and a blue one?

I’ve been working on **OpenTrainyard**, a browser game inspired by Matt Rix’s Trainyard. Lay tracks and time the trains to meet. There are 42 puzzles to start with, and you can play offline.

[**Play in your browser**](https://chiamaslab.github.io/opentrainyard-play/) · [Import the original puzzles](https://chiamaslab.github.io/opentrainyard-play/#import) · [Source code](https://github.com/chiamaslab/OpenTrainyard)

<br clear="right">

## [coffee bean experiment](https://github.com/chiamaslab/CoffeeBeans)

<a href="https://github.com/chiamaslab/CoffeeBeans"><img align="right" src="https://raw.githubusercontent.com/chiamaslab/chiamaslab/main/assets/coffee-beans.png" width="19%" alt="Two white beans highlighted among 12 black and 12 white beans on the first draw"></a>

Can you predict the color of the last bean in the can?

I built **CoffeeBeans** to try it one draw at a time. Draw two beans at random. If they match, put back a white bean. If they differ, put back a black one.

[**Run in your browser**](https://chiamaslab.github.io/CoffeeBeans/) · [Run locally](https://github.com/chiamaslab/CoffeeBeans#run) · [Python simulation](https://github.com/chiamaslab/CoffeeBeans/blob/main/simulation.py)

<br clear="right">
