The following is a list of frequently asked questions for Universal Media Server.
Click on the questions below to see the answer. You can then click on the name of the question above its answer to go back to the menu.

  * #### [General][6]

    1. [Is UMS open source?][7]
    2. [Is UMS free?][8]
    3. [What are the reasons for developing UMS instead of PMS?][9]
    4. [How can I donate to the project?][10]
    5. [Where can i download old UMS versions?][30]
  * #### [Setup][11]

    1. [Which codecs or codec packs should I install for the best file-support?][12]
    2. [How can I launch UMS with a custom profile?][13]
    3. [The program will not start][14]
    4. [My device can't find UMS][14]
  * #### [Video/subtitle problems][15]

    1. [How can I stop videos from stuttering?][16]
    2. [Why aren't Live Subtitles showing up for my language?][17]
    3. [Why aren't my subtitles working?][18]
  * #### [Renderer Support][19]

    1. [My device is not supported by UMS. How can I create a custom renderer.conf to make UMS recognize my device?][20]
    2. [If my PS3 has been on for a while and then I start UMS, they do not connect with eachother][21]
    3. [My renderer support do not satisfy me][31]
    4. [My renderer is not recognized][32]

### General

#### [Is UMS open source?][22]

Yes, completely.

#### [Is UMS free?][22]

Yes, and it always will be.

#### [What are the reasons for developing UMS instead of PMS?][22]

UMS was started with the belief that more can be achieved with a fresh start with new people and new ideas.

#### [How can I donate to the project?][22]

Donations are very appreciated, they help us with server costs. You can use the button below:

[![btn_donateCC_LG.gif][28]][29]

Another way to contribute is to donate hardware so we can test it ourselves, so if you are upgrading to a new device and have no need for the old one please consider it.

### Setup

#### [Which codecs or codec packs should I install for the best file-support?][22]

When using the default options in UMS, no codecs are needed. The only time you need codec is to use the AviSynth engine.
In that case we recommend using [K-Lite Mega Codec Pack][24].
If you already have codecs or a codec pack installed, uninstall them first and restart the computer before installing K-Lite.
In the installer options select "Lots of stuff", the rest can be left at defaults.

#### [How can I launch UMS with a custom profile?][22]

There are three ways to set up UMS for custom profiles:

  1. GUI:

You can select a custom profile (i.e. UMS.conf) or create a new one by launching UMS via the "Universal Media Server (Select Profile)" Start Menu shortcut on Windows and Linux. A similar shortcut/launcher may be available in builds on other platforms.

A profile can be loaded by navigating to a directory with a saved .conf file and selecting it.

A profile can be created either by navigating to a directory without a UMS.conf file (the profile will be saved there as UMS.conf), or navigating to any directory and manually adding the profile filename (with a .conf extension) after the directory in the file name field.

Note: new profiles should be saved via the Save button in the GUI if they are to be reused, and each profile should use a different port if it needs to run at the same time as other profiles.

To distinguish between different profiles in the renderer, set the name option (this must currently be set manually in the .conf file) e.g.:
```
name = My Profile
```
If no name is specified, the hostname is used.
  2. Environment Variable (Advanced):

UMS also supports multiple profiles by means of the UMS_PROFILE [environment variable][25].

If this variable is unset, the default profile directory is used to locate UMS.conf (and WEB.conf, if used).

If UMS_PROFILE is an absolute or relative (to the working directory) path pointing to an existing directory, then UMS.conf is loaded from and saved to that directory. If UMS_PROFILE is set, but doesn't point to an existing directory, it is assumed to be a relative or absolute path to a profile file. Note: while the file doesn't need to exist, the directory containing it must exist if the file is to be saved.

Examples:
```
UMS_PROFILE=UMS.conf ./UMS.sh
UMS_PROFILE=relative/path/to/profile.conf ./UMS.sh
UMS_PROFILE=/absolute/path/to/myprofile.conf ./UMS.sh
```
  3. Property (Advanced):

The profile file/directory can also be set via the ums.profile.path property e.g.

```
java -Dums.profile.path=/path/to/UMS.conf net.pms.PMS
```
#### [The program will not start][22]

This can often be fixed by uninstalling Java, restarting the computer, then installing it again.

#### [My device can't find UMS][22]

UMS requires following ports for proper functioning.
* 1900 (tcp/udp) For UPnP communication
* 9001 (tcp) For UMS web access (configurable)
* 5001 (tcp) For serving media files (configurable)

These must be allowed in [firewall settings](https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/Firewall-Settings). The process differs by operating system.

### Video problems

#### [How can I stop videos from stuttering?][22]

Usually this is due to wireless connections being too slow.
To make the videos use less bandwidth you can go to the Transcoding Settings tab and select a new value in the "Video quality settings" option.
Try moving down the list until your video plays smoothly.

#### [Why aren't Live Subtitles showing up for my language?][22]

Make sure your language is in your priority list. You can do this by going to the "Transcoding Settings" tab, then selecting the "Subtitles settings" tab on that page, and add your language to the "Subtitles language priority" input box.
If that doesn't fix it, the subtitle probably doesn't exist for your language.

#### [Why aren't my subtitles working?][22]

The most likely reason is that your priority settings are not what you would prefer.
You can see your priority settings on the Transcoding Settings tab, in the Subtitles settings section of that tab.

The default value for the "Audio/subtitle language priority" setting for English users is:
```
eng,off;*,eng;*,und
```
Which means:
If the audio is English, turn subtitles off. If the audio is anything else, display either English or Undefined subtitles.

If you would like to always display subtitles, you can change it to something like:

`*,*`
Or just leave it blank.

In the future, there will be a more graphical way to choose your priorities.

### Renderer Support

#### [My device is not supported by UMS. How can I create a custom renderer.conf to make UMS recognize my device?][22]

UMS contains a directory "renderers" which contains the renderer configuration profiles for all devices that are supported.
Every configuration profile serves two purposes:

\- Allow UMS to recognize a specific renderer when it tries to connect
\- Define the possibilities of that renderer

When UMS does not recognize your device properly, it means none of the renderer configuration profiles (or the wrong one) matches your device.
The result is that UMS displays an "Unknown Renderer" or an unrelated device, and since it does not know the possibilities of your renderer, it cannot provide optimized output for your device.

**Solution:**
You can try creating your own renderer configuration file. For a detailed description of all available options in a configuration file, examine the file "[DefaultRenderer.conf][26]".
The steps below explain how to create a basic .conf file.



  1. Shut down UMS.
  2. Create a directory named "backup" and copy all .conf files in the "renderers" directory to it.
  3. Remove all .conf files from the "renderers" directory.
  4. Choose the .conf file that matches your device most. For example, if your Samsung TV is not recognized, "Samsung.conf" might be a good place to start from. If you do not know which one to choose, pick "DefaultRenderer.conf" as starting point.

  5. Copy the chosen .conf file to the "renderers" directory and rename it as your device.
  6. Open your .conf file with your favorite text editor. Look for the line that defines "UserAgentSearch" and change it to:

```
UserAgentSearch = This should not match anything
```
Look for "UserAgentAdditionalHeader" and "UserAgentAdditionalHeaderSearch" as well, make sure they are empty:

```
UserAgentAdditionalHeader =
UserAgentAdditionalHeaderSearch =
```

  7. Start UMS
  8. Connect your device to UMS. If possible, try to browse UMS and play some media as well. Chances are it does not work at all. This is fine, since we are only after logging information.
  9. Open the file "debug.log". If you do not know where it lives on your file system, there is a button "debug.log" on the "Traces" tab in UMS that will open an editor.
  10. Shut down UMS
  11. Look for lines containing "User-Agent" in your "debug.log" and examine the "Received on socket" lines, for example:

```
[New I/O server worker #1-1] TRACE 11:05:50.702 Received on socket: Date: Sun, 02 Oct 2011 09:12:22 GMT
[New I/O server worker #1-1] TRACE 11:05:50.702 Received on socket: Host: 192.168.0.16:5001
[New I/O server worker #1-1] TRACE 11:05:50.703 Received on socket: User-Agent: UPnP/1.0
[New I/O server worker #1-1] TRACE 11:05:50.703 Received on socket: X-AV-Client-Info: av=5.0; cn="Sony Computer Entertainment Inc."; mn="PLAYSTATION 3"; mv="1.0";
```
These lines were captured from a PlayStation 3 trying to connect to UMS and play some media files.
The first two lines are not relevant, but the last two are interesting. They identify the device to UMS.

When you search the "debug.log", you might find that the identifying information is not always the same for each request.

For example (edited for readability):
```
Received on socket: User-Agent: PLAYSTATION 3
...
Received on socket: User-Agent: UPnP/1.0
Received on socket: X-AV-Client-Info: av=5.0; cn="Sony Computer Entertainment Inc."; mn="PLAYSTATION 3"; mv="1.0";
...
Received on socket: User-Agent: UPnP/1.0 DLNADOC/1.50
Received on socket: X-AV-Client-Info: av=5.0; cn="Sony Computer Entertainment Inc."; mn="PLAYSTATION 3"; mv="1.0";
```
As you can see, the device does not always send the same "User-Agent" information.
Now you need to integrate this knowledge into your .conf file:
  12. Extract all different "User-Agent" snippets from the "debug.log" and copy them into your .conf file as a mental note. For example:


PlayStation 3 uses the following strings:
```
User-Agent: PLAYSTATION 3
---
User-Agent: UPnP/1.0
X-AV-Client-Info: av=5.0; cn="Sony Computer Entertainment Inc."; mn="PLAYSTATION 3"; mv="1.0";
---
User-Agent: UPnP/1.0 DLNADOC/1.50
X-AV-Client-Info: av=5.0; cn="Sony Computer Entertainment Inc."; mn="PLAYSTATION 3"; mv="1.0";
```

  13. Edit the "UserAgentSearch" so it matches the headers that you discovered. If there are extra headers that can help with identification, use the "UserAgentAdditionalHeader" and "UserAgendAdditionalHeaderSearch" settings as well. For the PS3, this results in:
```
UserAgentSearch = PLAYSTATION
UserAgentAdditionalHeader = X-AV-Client-Info
UserAgentAdditionalHeaderSearch = PLAYSTATION
```
These lines should be interpreted as [i]"if the 'User-Agent' header contains 'PLAYSTATION' or if the 'X-AV-Client-Info' header contains 'PLAYSTATION' we have a definite match with the PS3"[/i].

Note that we did not try to match "UPnP/1.0". That string is too generic; another device might use the same string and UMS would wrongly identify it as a PS3. Hence the match for 'PLAYSTATION', which is very specific for the PS3 and no other device. Be sure to look for a specific match for your device as well.

Now UMS will be able to positively match your device to your .conf file. From now on, it will use your .conf file to determine what the device is capable of. Try to determine what formats your device supports, using its manual or Google.  

  14. Configure the .conf file for your device. Refer to "DefaultRenderer.conf" for a detailed description of each option. At the very least, make sure you configure these settings:
```
Video
Audio
Image
MediaInfo
TranscodeVideo
TranscodeAudio
```
You can uncomment other settings if you are not sure they would work for your device.  
**Tip:** If you define `MediaInfo = true` and do not define any "Supported" lines, UMS is forced to transcode everything. This is the best way to find out the correct values for `TranscodeVideo =` and `TranscodeAudio =` for your device.


  15. Start UMS and connect your device to it. UMS should recognize it now. If your device is not recognized, return to step 14
  16. Try to open media. If it does not work, try different settings for the "TranscodeVideo" and "TranscodeAudio" options in your .conf file. See "[DefaultRenderer.conf][26]" for a detailed description of the options.

From there on, you can tune your .conf file by adding "Supported" lines and configuring more options. Use the backup .conf files of similar devices for inspiration.

Restart UMS every time you want to view the results.

Be sure to share your working results on the [Alternative Media Renderers][27] forum.

#### [If my PS3 has been on for a while and then I start UMS, they do not connect with eachother][22]

This is a bug caused by a PS3 firmware update and was first reported in early June 2012.
You can fix it by reverting to an older version of the PS3 firmware or just by restarting your PS3.  

#### [My renderer support do not satisfy me][31]  

Read carefully your _**DefaultRenderer.conf**_ and _**UMS.conf**_ configuration files, and tweak your renderer as necessary to satisfy your needs.  
Please, consider taking the time to report your enhancements to UMS community. Thank you ;-)

#### [My renderer is not recognized][32]  

Disable the firewall(s) and anti-virus running on your computer, your router should protect you but if you are scared you can disconnect your computer from Internet access while doing that test, and then run UMS for a new try.  
After that, if it work as expected, you will just need to configure your firewall / anti-virus correctly.  
If that didn't helped, consider edit your _UMS.conf_ file found into your profile folder, and add this line:  
`chromecast_extension = false`  
Then run a new time UMS for an other try.

Note: macOS users will find their _UMS.conf_ file following this path: _/home//Library/Application Support/UMS_  

***
Home: [Home][23]

   [1]: http://www.universalmediaserver.com/faq/?ModPagespeed=noscript
   [2]: http://www.universalmediaserver.com/faq/
   [3]: http://www.universalmediaserver.com/forum/
   [4]: https://github.com/UniversalMediaServer/UniversalMediaServer/issues?state=open
   [5]: https://github.com/UniversalMediaServer/UniversalMediaServer/
   [6]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/FAQ#wiki-general-1
   [7]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/FAQ#wiki-is-ums-open-source
   [8]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/FAQ#wiki-is-ums-free
   [9]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-what-are-the-reasons-for-developing-ums-instead-of-pms
   [10]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-how-can-i-donate-to-the-project
   [11]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-setup-1
   [12]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-which-codecs-or-codec-packs-should-i-install-for-the-best-file-support
   [13]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-how-can-i-launch-ums-with-a-custom-profile
   [14]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-the-program-will-not-start
   [15]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-video-problems
   [16]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-how-can-i-stop-videos-from-stuttering
   [17]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-why-arent-live-subtitles-showing-up-for-my-language
   [18]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-why-arent-my-subtitles-working
   [19]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-renderer-support-1
   [20]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-my-device-is-not-supported-by-ums-how-can-i-create-a-custom-rendererconf-to-make-ums-recognize-my-device
   [21]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-if-my-ps3-has-been-on-for-a-while-and-then-i-start-ums-they-do-not-connect-with-eachother
   [22]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/FAQ#FAQMenu
   [23]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki
   [24]: http://www.codecguide.com/download_k-lite_codec_pack_mega.htm
   [25]: http://en.wikipedia.org/wiki/Environment_variable
   [26]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/renderers/DefaultRenderer.conf
   [27]: http://www.universalmediaserver.com/forum/viewforum.php?f=5
   [28]: https://raw.github.com/UniversalMediaServer/UniversalMediaServer/master/src/main/external-resources/documentation/images/btn_donateCC_LG.gif
   [29]: https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=86EZ3CGNMZB5G
   [30]: https://sourceforge.net/projects/unimediaserver/files/Official%20Releases/
   [31]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-my-renderer-support-do-not-satisfy-me
   [32]: https://github.com/UniversalMediaServer/UniversalMediaServer/wiki/faq#wiki-my-renderer-is-not-recognized
  