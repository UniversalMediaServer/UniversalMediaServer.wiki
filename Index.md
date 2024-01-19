# Universal Media Server documentation

Universal Media Server (UMS) is a [DLNA][1] compliant [UPnP][2] Media Server. Originally written to support the PlayStation 3, it has been expanded to support a range of other media renderers, including Xbox 360 and various Samsung and Sony televisions. Written in Java, it streams or transcodes many different media formats with minimum configuration from many platforms. It is supported by the MPlayer and FFmpeg packages.

## Contents

  * [[Introduction|]]
  * [[Networking and technical basics|Networking]]
    * [[SSL issue|]]
  * [[Installation and basic configuration|Installation]]
    * [[Linux install|Linux-install-instructions]]
    * [[DVD encryption|]]
    * [[Headless mode|]]
    * [[Mac OS X issue|]]
  * [[General configuration|]]
    * [[Security and Privacy|]]
  * [[Navigation / Share settings|Navigation-Share]]
    * [[Thumbnails, covers art, artworks|Navigation-Share]]
    * [[Combination and location of the folders|Virtual-Folders]]
  * [[Transcoding settings|Transcoding]]
    * [[Audio and Subtitles|]]
    * [[Video settings|]]
  * [[External applications|]]
    * [[VLC media player|VideoLAN]]
    * [[AviSynth|]]
    * [[CoreAVC|]]
  * [[Web interface|]]
  * [[ChromeCast|]]
  * [[Command line arguments|]]
  * [[Pushing media to a renderer|]]
  * [[Editing / Creating a custom device configuration|Creating-a-custom-device-configuration]]
  * [[How to change to TRACE logging|]]
  * [Frequently Asked Questions (FAQ)][14]
  * [[Useful links|Links]]

## Development

If you like this program, you can donate here. Thank you for your support !

[![btn_donateCC_LG.gif][16]][19]

## Current features

  * Ready to launch and play. No codec packs to install. No folder configuration and pre-parsing or this kind of annoying thing. All your folders are directly browsed by the PS3, there's an automatic refresh also.
  * Real-time video transcoding of MKV/FLV/OGM/AVI, etc.
  * Direct streaming of DTS / DTS-HD core to the receiver
  * Remux H.264/MPEG-2 video and all audio tracks to AC-3/DTS/LPCM in real time with tsMuxeR when H.264 is PS3/Level4.1 compliant
  * Full seeking support when transcoding
  * DVD ISOs images / VIDEO_TS Folder transcoder
  * OGG / FLAC / MPC / APE / AAC / M4A / ATRAC / MP3 / AC3 / DTS / DTS-HD / WAV / AIFF / DSD ... audio transcoding
  * Thumbnail generation for Videos
  * You can choose with a virtual folder system your audio/subtitle language on the PS3!
  * Simple streaming of formats PS3 natively supports: MP3/JPG/PNG/GIF/TIFF, all kind of videos (AVI, MP4, TS, M2TS, MPEG)
  * Display RAW camera thumbnails (Canon / Nikon, etc.)
  * ZIP/RAR files as browsable folders
  * Support for pictures based feeds, such as Flickr and Picasaweb
  * Internet TV / Web Radio support with VLC, MEncoder or MPlayer
  * Podcasts audio/ Video feeds support
  * Basic Xbox360 support
  * FLAC 96kHz/24bits/5.1 support
  * Windows Only: DVR-MS remuxer and AviSynth alternative transcoder support
  * Chromecast support
  * Images support (DNG/PPM/PGM/ARW/PEF/RAF/NEF/CR2/RW2/TIFF/JPEG/GIF/PNG/...)

## Credits

These instructions would not exist without the invaluable efforts of Otmanix and meskibob on the forums.

DeFlanko used a Conversion tool "HTML to Markdown" with the help of this tool for the Wiki: [Fuck Yeah Markdown][17]

* * *

  * Next: [[Introduction|]]
  * Home: [[Home|]]

   [1]: http://en.wikipedia.org/wiki/Digital_Living_Network_Alliance
   [2]: http://en.wikipedia.org/wiki/UPnP
   [14]: http://www.universalmediaserver.com/faq/
   [16]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/documentation/images/btn_donateCC_LG.gif
   [17]: http://fuckyeahmarkdown.com/
   [19]: https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=86EZ3CGNMZB5G