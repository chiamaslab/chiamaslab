# Birds, bats, and a rack of amps

I built a picture frame that shows me which birds I missed. BirdNET-Go identifies birds by their calls. My version of [**FederFunk**](https://github.com/chiamaslab/federfunk) draws them on color E Ink. If a chickadee keeps calling, its portrait can grow.

<p align="center">
  <a href="https://github.com/chiamaslab/federfunk"><img src="https://raw.githubusercontent.com/chiamaslab/federfunk/main/docs/build/shelf.jpg" width="32%" alt="Heard Today on a shelf by the window"></a>
  <a href="https://chiamaslab.github.io/federfunk/#names"><img src="https://raw.githubusercontent.com/chiamaslab/federfunk/main/docs/build/front.jpg" width="32%" alt="Bird illustrations on the 13.3-inch color E Ink screen"></a>
  <a href="https://chiamaslab.github.io/federfunk/#frame"><img src="https://raw.githubusercontent.com/chiamaslab/federfunk/main/docs/build/back.jpg" width="32%" alt="ESP32-S3 and battery mounted on the back of the frame"></a>
</p>

[**Build guide**](https://chiamaslab.github.io/federfunk/) · [Demo](https://github.com/chiamaslab/federfunk/blob/main/naturalist/README.md#try-it) · [89 illustrations](https://chiamaslab.github.io/federfunk-artwork/)

## Bats over Ethernet

<a href="https://chiamaslab.github.io/federfunk-artwork/#spotted-bat-flight"><img align="right" width="30%" src="https://raw.githubusercontent.com/chiamaslab/federfunk-artwork/main/bats/spotted-bat-flight.png" alt="Spotted bat in flight, an AI-generated illustration from FederFunk Naturalist"></a>

I use an ESP32-P4 to put an [**AudioMoth**](https://github.com/chiamaslab/esp32-p4-audiomoth) ultrasonic microphone on my network. One Ethernet cable carries power out and two audio streams back. I can record the original 384 kHz audio while BirdNET-Go analyzes a 256 kHz stream for bat calls.

[**Hardware**](https://github.com/chiamaslab/esp32-p4-audiomoth#hardware-and-versions) · [Tests](https://github.com/chiamaslab/esp32-p4-audiomoth#recorded-validation-and-limits) · [Art credits](https://github.com/chiamaslab/federfunk-artwork)

## Three zones, one server

I can restart the kitchen without interrupting a song on the patio. My [**AirPlay 2 setup**](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync) runs one Linux container per zone on Proxmox. Each gets its own USB sound card, stereo amp, and pair of ceiling speakers.

[![AirPlay from a phone to the amp rack and ceiling speakers in the kitchen, living room, and pool area](https://raw.githubusercontent.com/chiamaslab/proxmox-airplay2-shairport-sync/main/docs/images/three-zones.jpg)](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync#how-the-audio-gets-there)

[**Build one zone**](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync/blob/main/docs/setup.md) · [My setup](https://github.com/chiamaslab/proxmox-airplay2-shairport-sync/blob/main/docs/original.md)
