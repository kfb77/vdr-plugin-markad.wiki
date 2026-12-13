# Description

* Author: Jochen Dolze
* Current Developer: kfb77 (Contact via [VDR Portal](https://www.vdr-portal.de/))

A program for automatically setting editing marks (cut marks) for commercial breaks during a broadcast. Additionally, markad attempts to detect the actual start and end of a show.

During playback, you can use these cut marks to skip commercials. Alternatively, you can use VDR, external editing programs (e.g., ProjectX), or markad itself to cut the recording. However, depending on the channel and the broadcast, the detection is not always perfect and should be checked and manually adjusted if necessary.

Markad is a standalone program that can be started via a manual command-line execution, through custom scripts, or directly by VDR using the markad plugin.

# How it works
## Marks Criteria
The following criteria are used to detect marks, prioritized in this order if multiple features are identified:
* Change in the number of audio channels in Dolby Digital tracks (commercials are currently 2-channel on most networks)
* Change in the aspect ratio from 4:3 to 16:9 (and vice versa)
* Black horizontal bars ("letterbox") for broadcasts in 4:3 and 16:9 formats
* Black vertical bars for broadcasts in 4:3 format (16:9 aspect ratio)
* Change in the station logo
* Brief, completely black frame

## Logo Detection
### Mechanism

Logo detection requires 4 steps: 

* Decoding the video stream and cropping the image area of interest
* Edge detection using the Sobel operator
* Masking with the existing logo
* Comparing the result with the existing logo (from the previous step)

If the image contrast is too bright compared to the logo, the edge detection delivers poor results. In this case, a logo change might not be detected, or false detections may occur.

### Logo Cache
Logos for the logo cache must be created manually; they are not included with markad. To minimize issues with logo detection, the logos within the logo cache must be continuously and manually checked for accuracy when using it. TV channels change their logos frequently, and outdated logos in the cache will cause detection to fail. If a channel uses different logos (for example, for live broadcasts) or positions the logo differently, the logo cache must not be used for that specific channel. 

It is recommended to let markad detect the logo automatically for each individual recording (`--autologo=2`) and to completely avoid using the logo cache. The only exception is recordings shorter than 10 minutes, as finding the logo reliably within that timeframe is usually not possible.

## Known Issues

markad can mark the start and end of a broadcast using the same criteria applied for detecting commercial breaks (if no start or end mark can be detected, the timer's pre-padding and post-padding times are used instead).

In the following scenarios, markad delivers poor results regarding start and end detection:

* A 16:9/Stereo broadcast is followed by another 16:9/Stereo broadcast without any interruption in the logo 
* A 4:3 broadcast is followed by another 4:3 broadcast without a change in the aspect ratio

In general, logo detection is the least reliable of all detection methods because:
* Channel logos are not shown at the exact start of a broadcast, but rather *n* seconds later (or they animate from the center to their final position); however, markad only sets a mark once the logo is reliably detected.
* Single commercials shown directly before the actual commercial break are sometimes broadcast with the channel logo active, causing them to be falsely included as part of the main program.

## Optimization of Logo Marks
Since logo detection has limited reliability and can be imprecise in timing (as described above), markad attempts to further optimize these marks. The following methods are used:
### Special Logos
Detection of scenes where the channel logo is replaced by logos of the current show. These instances are then ignored.
### Black Frame and Audio Mutes
Detection of short intervals before or after a logo change where the audio is missing or a completely black frame is broadcast. Logo marks are then moved to these positions.
### VPS
VPS signals can be recorded during the recording (`marks.vps`) to be used later for optimizing the marks. If the `epg2vdr` plugin is installed, "DVB/EPG in Datenbank eintragen" (Add DVB/EPG to database) must be set to "Ja" (Yes).

## Cutting Functions
Users who use markad to mark commercials in films should not blindly activate the cutting function in VDR for that film. Depending on how a station inserts commercials, a few commercial frames may remain, or a few film frames may be cut out. Scenes at the beginning can also be lost, for example, if the film has already started but the intro text is shown later.

### Moving Editing Marks in VDR
To move the editing marks, start the playback of the recording, jump to the individual marks using the `[7]` (jump back) or `[9]` (jump forward) keys on the remote control, and fine-tune them with `[4]` (back) or `[6]` (forward). Once you are satisfied with the result, press `[2]`: The cutting process will then start.
If you prefer to cut without creating a copy, you should take a closer look at `cutinplace`.

### Cutting with markad
markad itself also includes a cutting function. Manual optimization of the marks is not possible with this method, but the original recording is preserved. For details on usage, see the "Options" chapter.

# Installation

## Versions
### Production Version
[https://github.com/kfb77/vdr-plugin-markad](https://github.com/kfb77/vdr-plugin-markad/tree/master)

The latest tag is always the recommended version for distributions or self-built installations.

### Development Code
[https://github.com/kfb77/vdr-plugin-markad/tree/V04](https://github.com/kfb77/vdr-plugin-markad/tree/V04)

This represents the current state of ongoing development. There are no tags here. Use for testing purposes only.

## Distributions
The following VDR-specific distributions provide markad:
* **yavdr** (vdr-plugin-markad-ng: [Ubuntu 20.04](https://launchpad.net/~yavdr/+archive/ubuntu/experimental-vdr), [Ubuntu 22.04](https://launchpad.net/~seahawk1986-hotmail/+archive/ubuntu/jammy-vdr))
* **[MLD](https://www.minidvblinux.de/?lc=de)**
* **[VDR4Arch](https://github.com/VDR4Arch/vdr4arch)**
* **easyVDR**

Furthermore, it is included in the following Linux distributions: Debian, Ubuntu, and Fedora.


## Hardware Requirements
None

## System Requirements
The video hard drive must be mounted with the "noatime" option (entry in `/etc/fstab` under the Options column).

## Software Requirements
* build-essential 
* gcc             >= 4.8.4
* git
* pkg-config or pkgconf
* vdr-dev         >= version 2.2
* libavcodec-dev  >= 58.134.100 (FFmpeg 4.4.2)
* libavformat-dev
* libavfilter-dev
* libswresample-dev

## Installation from Source Code
* **git clone git://github.com/kfb77/vdr-plugin-markad** to download the source code
* **make all** to compile the program
* **make install** to install the program

### Debian/Ubuntu Example
```
cd /usr/src
sudo apt-get install build-essential git pkgconf vdr-dev libavcodec-dev libavformat-dev libavfilter-dev libswresample-dev
sudo git clone git://github.com/kfb77/vdr-plugin-markad
cd vdr-plugin-markad
sudo make all
sudo service vdr stop
sudo make install
sudo service vdr start
```
# Starting markad
markad can either be executed manually or started by the VDR markad plugin.

## Execution via the VDR markad Plugin
Recommended configuration of the markad plugin in the VDR settings when starting markad from the VDR plugin:

```
Settings - Plugin 'markad'
Execution: after
use VPS: yes
log VPS events: yes
during another recording: no
during playback: no
only scan channels with logo: no
delay shutdown?: yes
OSD message: no
SVDR port number: 6419
verbose logging: yes
log into recording directory: yes
hide main menu entry: no
extract logos from recording: enabled
full decoding of recording (WARNING: high CPU usage): yes
hardware acceleration: off
```
If markad was started via the VDR markad plugin before/after the recording ends, or via "svdrpsend PLUG markad mark <path to recording>", all currently active markad processes are displayed in the VDR menu under "markad status". These are then also monitored by the VDR to delay the shutdown of the computer.
markad processes started via the command line or script are not displayed here and are not monitored.

## Manual Execution
### Plugin Base Configuration for manual Execution
Recommended configuration of the markad plugin in the VDR settings for manual execution:

```
Settings - Plugin 'markad'
Execution: never
use VPS: yes
log VPS events: yes
```

### manual execution of markad
markad [options] <cmd> \<path to recording\>

Execution is recommended with the following parameters:

markad --loglevel=3 --log2rec --vps --fulldecode nice <path to recording>

### Additional Options

|Short|Long|Description|
|:----|:-------|:------------------------------------------|
|-b|--background|Runs markad as a background process|
|-l|--logocachedir|Directory of the reference logos|
|-p|--priority|Priority when markad runs as a background process [20...-20] default: 20|
|-r|--ioprio=<class>[,<level>] | I/O priority of the markad process <br/> class 1 = Realtime (level 0-7, default level: 4) <br/> class 2 = Best-effort (level 0-7, default level: 4) <br/> class 3 = Idle (no level for this class) <br/> markad default is class = 3 (Idle). The selected I/O priority only takes effect on the system if a disk scheduler that supports I/O priorities is used (for example [BFQ](https://docs.kernel.org/block/bfq-iosched.html)). Information on how to check which scheduler is active and how to change it can be found in the wiki of the respective distribution (for example [Ubuntu IOSchedulers Wiki](https://wiki.ubuntu.com/Kernel/Reference/IOSchedulers)). This value should not be increased, as markad is highly I/O intensive and may otherwise affect other applications on the system.|
|-v|--verbose|Increases the log level, can be specified multiple times|
|-B|--backupmarks|Backs up an existing marks.vdr to marks0.vdr|
|-L|--extractlogo=<direction>[,width,[height]]|Extracts a logo from a recording into the recording directory <br/> <direction> 0 = top left, 1 = top right, 2 = bottom left, 3 = bottom right<br/> <width>  (50-480), default 192 (SD) 288 (HD) <br/> <height> (20-250), default 100 (SD) 180 (HD)|
|-O|--OSD|Sends an OSD message to VDR for start and end|
|-R|--log2rec|Saves the log file into the recording directory|
|-T|--threads=<number>| Number of threads for libavcodec <br/> max. 16 (default: 1)|
|-V|--version|Displays the markad version number|
||--ac3reencode|Re-encodes the AC3 audio track while reducing its volume. The goal is to obtain MP2 and AC3 tracks of equal volume. Requires --cut.|
||--autologo=<option>|0 = only use existing logos from the logo cache directory <br/> 1 = extract logo from the recording; if not possible, use an existing logo from the logo cache <br/> 2 = use an existing logo from the logo cache; if none is found, extract the logo from the recording and save it in the recording directory (default) |
||--cut|Cuts the recording based on the detected marks and saves the result in the recording directory. The original recording is preserved. |
||--smartencode|Requires --cut; frame-accurate cutting, re-encodes the video only before/after the cutting marks|
||--fullencode=<streams>|Re-encodes the video generated by --cut <br/> <streams> all = keep all video and audio streams of the recording<br/> best = only the best video and audio stream are preserved |
||--fulldecode|Fully decodes the recording (not just i-frames) and sets marks at the exact location (otherwise only at i-frame positions). Since many logo interruptions are now very short, this yields significantly better marks. This increases the runtime by approximately a factor of 4.
||--loglevel=<level>|Sets the log level to a specific value <br/> 1=error 2=info 3=debug 4=trace|
||--markfile=<markfilename>|Sets a different name for the output file of the marks, for testing purposes only|
||--nopid|Does not create a markad.pid file in the recording directory|
||--online={1,2} <br/> default is 1 | For internal use only when executed by the plugin. Not for use via the command line.<br/> If this parameter is specified, markad will start during the recording when called with cmd=before. <br/> If --online=2 is specified, this happens for every recording; otherwise, only for live recordings. <br/> The online scan starts approx. 10 seconds after the recording begins and continues every 15 seconds thereafter.|
||--svdrphost|Target host for OSD messages. Default: 127.0.0.1|
||--svdrpport|Port for OSD messages. Extracted from /etc/services if available. Otherwise default: 2001 up to version 3.0.24, 6419 from version 3.0.25 onwards|
||--hwaccel=<method>| Method: vdpau, cuda, vaapi, vulkan, ... <br/> In general, anything supported by the installed FFmpeg version and hardware can be used. <br/> List of methods: ffmpeg -hide_banner -hwaccels <br/> List of encoders: ffmpeg -hide_banner -encoders \| grep <method> <br/> The respective requirements for the method must be met: <br/> **vdpau:** requires a functioning X11 display <br/> **vaapi:** requires an Intel GPU, write access for markad to /dev/dri/*, and intel-media-va-driver-non-free for encoding <br/> If the installed FFmpeg version or the hardware does not support the desired method (or individual codecs), markad will fall back to the software decoder. <br/> Encoding with hardware acceleration is only possible if the entire recording is contained in a single TS file; otherwise, the software encoder is used. |
||--hwaccel-device=<path_to_device>|Path to the hardware acceleration device to use. Useful for multi-GPU systems to bypass the default device, e.g.: /dev/dri/renderD129|
||--vaapi-driver=<driver_name>|Forces a specific VA-API driver name via the FFmpeg dictionary. Bypasses dropped environment variables when running via sudo, e.g.: i965, iHD|
|| --perftest | Performs a performance test and writes a comparison between the hardware and software decoder into the log file|
|cmd | one of: ||
||-|dummy-parameter if called directly|
||nice|runs markad directly and with nice(19)|
||after|markad started by vdr after the recording is complete|
|||only used by markad plugin internal call, do not use it for command line start|
||before|markad started by vdr before the recording is complete, only valid together with --online|
|||only used by markad plugin internal call, do not use it for command line start|
||edited|markad started by vdr in edit function and exits immediately|
|||only used by markad plugin internal call, do not use it for command line start|


# Support
Suggestions for improvement, questions, problems, or bugs can be posted either as an [Issue](https://github.com/kfb77/vdr-plugin-markad/issues) or in the [VDR Portal Forum](https://www.vdr-portal.de/).

When doing so, please run markad with at least the following parameters:

markad --loglevel=3 --log2rec --vps --fulldecode nice <path to recording>

and post the files markad.log, markad.vps, vps.log, marks, and info from the recording directory.

# Links
### [VDR](http://www.tvdr.de/)
### [VDR Portal Forum](https://www.vdr-portal.de/)

