# my random tech projects and hopefully a little art

## federfunk naturalist edition

<a href="https://github.com/chiamaslab/federfunk"><img align="right" src="https://raw.githubusercontent.com/chiamaslab/federfunk/main/docs/build/shelf.jpg" width="19%" alt="FederFunk’s Heard Today frame on a shelf by the window"></a>

I built a picture frame that shows me the birds that visited today.

BirdNET-Go identifies birds by their calls. My version of [**FederFunk**](https://github.com/chiamaslab/federfunk) draws them on color E Ink. If a chickadee keeps calling, its portrait can grow.

[**Build guide**](https://chiamaslab.github.io/federfunk/) · [Demo](https://github.com/chiamaslab/federfunk/blob/main/naturalist/README.md#try-it) · [89 illustrations](https://chiamaslab.github.io/federfunk-artwork/) · [Art credits](https://github.com/chiamaslab/federfunk-artwork)

<br clear="right">

## ethernet ESP32 ultrasonic microphone

<a href="https://github.com/user-attachments/assets/e504ecee-6595-4ecc-b0fe-2d725d8b6163"><img align="right" width="19%" src="https://github.com/user-attachments/assets/e504ecee-6595-4ecc-b0fe-2d725d8b6163" alt="AudioMoth USB microphone wired to the ESP32-P4 Ethernet board"></a>

I use an ESP32-P4 to put an [**AudioMoth**](https://github.com/chiamaslab/esp32-p4-audiomoth) ultrasonic microphone on my network.

One Ethernet cable carries power out and two audio streams back. I can record the original 384 kHz audio while BirdNET-Go analyzes a 256 kHz stream for bat calls.

[**Hardware**](https://github.com/chiamaslab/esp32-p4-audiomoth#hardware-and-versions) · [Tests](https://github.com/chiamaslab/esp32-p4-audiomoth#recorded-validation-and-limits)

<br clear="right">

## Three zones, one server

I can restart the kitchen without interrupting a song on the patio. My [**AirPlay 2 setup**](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync) runs one Linux container per zone on Proxmox. Each gets its own USB sound card, stereo amp, and pair of ceiling speakers.

[![AirPlay from a phone to the amp rack and ceiling speakers in the kitchen, living room, and pool area](https://raw.githubusercontent.com/chiamaslab/proxmox-airplay2-shairport-sync/main/docs/images/three-zones.jpg)](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync#how-the-audio-gets-there)

[**Build one zone**](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync/blob/main/docs/setup.md) · [My setup](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync/blob/main/docs/original.md)
