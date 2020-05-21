I used my Raspberry Pi 4 as a home file server but I also tinker with it a little.

Things can go wrong and to avoid losing access to my files for longer than necessary, I bought a spare SD card and a USB adapter. The SD card is a clone from a backup of my main internal primary SD card.

First, I installed raspbian on the spare SD card. In this instance, I used the (Raspberry Pi Imager](https://www.raspberrypi.org/blog/raspberry-pi-imager-imaging-utility/). Your own ways will be just as good. The reason I chose the RPImager was to have a minimalist boot SD (i.e. `/boot` and `/` partitions only).

The next step is to create a mean of cloning the SD card.

There is a plethora of tools and approaches, all with their own use-case, together with their own pros and cons.

I wanted a solution that offers these features:
- trasportable backup for peace of mind, sharing, etc.
- performed entirely from the RPi4, remotely, without having to pop the SD cards, use another computer etc.
- faithfully clones the contents including all attributes
- space-efficient
- mountable image, to verify, browse or even restore files individually
- restorable to any appropriate device - in particular my primary and spare SD cards are not the same brand and have different geometry

I do not require differential or incremental backups.
