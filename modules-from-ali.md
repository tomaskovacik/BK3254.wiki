# IMPORTANT NOTE

take care what module you buy, where are version which did not have support for all features,read description of what you buy, for example here from aliexpress:

<img src="https://raw.githubusercontent.com/tomaskovacik/BK3254/master/bk3254_only_BT.png">

# TESTED MODULES:


MODULE|URL | UART | BT | FM | SD | USB | AUX | BUTTONS | BACK MARKINGS | X1 position | FW version
---|---|--- |---| ---|--- | --- | --- | --- | --- | --- | ---
BK3254|[32833631256.html](https://www.aliexpress.com/item/32833631256.html) | OK | OK | OK | OK | OK | OK | IO | F-6888 V1.2 2016-8-6 | LEFT | propbably 1.4 - see log
BK3254|[32960460914.html](https://www.aliexpress.com/item/32960460914.html) | OK | OK | OK | OK | OK | OK | IO | F-6888 V1.2 2016-8-6 | LEFT(on real module) | propbably 1.4 - see log
BK3266|[1005001682230861.html](https://www.aliexpress.com/item/1005001682230861.html)|||||||| F-6988 V2.3 ROHS ||

---------------------
[32833631256.html](https://www.aliexpress.com/item/32833631256.html) log:

AT+MQ 

XZX-BK3254-V1.1

COM+SPIN+1234

BT_WP

OK

IA

IA

BT_WP

AT+MP

 PN: 1234

COM+MPM1

PLAY_M1

COM+MPM0

PLAY_M0

AT+MN

NA: TEST179

---------------------------
[32960460914.html](https://www.aliexpress.com/item/32960460914.html) log:

AT+MQ

XZX-BK3254-V1.1

AT+SPIN+1234

AT+MP

 PN: 0000

COM+SPIN+1234

BT_WP

OK

IA

IA

BT_WP

AT+MP

 PN: 1234

AT+MN

NA: TEST139

COM+SPIN

EEROR

COM+MPM0 //"MPM0" //Repeat All Tracks (TF/USB disk mode)  correct: PLAY_ALL\n / error: ERR\n; from firmware 1.4: correct: PLAY_M0 \ n

PLAY_M0 

COM+MPM1 //"MPM1" //Single loop (TF/USB disk mode)  correct: PLAY_ONE\n / error: ERR\n; rom firmware 1.4: correct: PLAY_M1 \ n

PLAY_M1

AT+MP

 PN: 1234

notes:
on pictures is HYT

overview of ali site:

Support Infrared Remote Control
5. Support Voice Prompt
6. Support SD/TF Card Play
7. Support U-Disk Play
8. Support FM Radio
9. Support AUX Input
10.Support MIC
11.Support Serial Port AT Command
12.Support FM Channel Query
13.Support MP3 Song Number Query

-------------------------------------------------
[4001132372621.html](https://www.aliexpress.com/item/4001132372621.html) | ? | ? | ? | ? | ? | ? | ? | ? | middle | ?

cap fix on pin 

X1 in middle

F-6888

V1.1

2016-3-9


* 4. Support Infrared Remote Control
* 5. Support Voice Prompt
* 6. Support SD/TF Card Play
* 7. Support U-Disk Play
* 8. Support FM Radio
* 9. Support AUX Input
* 10.Support MIC
* 11.Support Serial Port AT Command
* 12.Support FM Channel Query
* 13.Support MP3 Song Number Que

not tested
------------------------------------------------------------------------------------------------
[1000005371900.html](https://www.aliexpress.com/item/1000005371900.html) | ? | ? | ? | ? | ? | ? | ? | ? | middle | ?

X1 on left

no picture of bottom side

Support for intelligent voice prompts and numbers function; integrated TF card playback; integrated mobile U disk playback; support for internal LINE-IN; support for internal FM radio.

buttons on JTAG pins

not tested
----------------------------------------------------------------------
https://www.aliexpress.com/item/4000055609398.html

X1 on left

bottom text:

F-6888

V1.2

2016-8-6

wireless music, support for simple data transfer. Support for intelligent voice prompts and digital functions; integrated TF card playback; integrated mobile U disk playback; support internal LINE-IN; support for internal FM radio.

no info how buttons are connected

not tested
----------------------------

https://www.aliexpress.com/item/32824037848.html

X1 on left

bottom text:

F-6888

V1.2

2016-8-6

 integrated TF card playback; integrated mobile U disk playback; support for internal LINE-IN; support for internal FM radio.

buttons on ADC



not tested
---------------------------
https://www.aliexpress.com/item/32838010222.html

X1 on left

 buttons are on JTAG pins

integrated TF card playback; integrated mobile U disk playback; support for internal LINE-IN; support for internal FM radio.


<a href="https://www.aliexpress.com/item/1-pcs-BK3254-Bluetooth-Module-4-1-F6888-Stereo-Audio-Module-FM-Radio-TF-Card-U/32833631256.html">This module at aliexpress</a> works with my breadboard adapter, at least one I buy few months back.

<a href="https://www.aliexpress.com/item/BK3254-Bluetooth-4-1-stereo-audio-module-support-FM-radio-TF-card-U-disk-infrared-remote/32811949610.html">This one</a> has only BT and AUX functionality, it's making popping noise, then the module is switching between internally generated sounds ("bluetooth mode", "AUX in mode") and BT or while switching from BT to AUX, probably need to use the mute pin for muting power amp, buttons are on ADC, in this PDF:  https://github.com/tomaskovacik/kicad-library/blob/master/library/datasheet/F-6888_bk3254/F-6888_BK3254_datasheet.pdf. I need to test this. Module which I receive has these markings: F-6888, V1.2 2016-8-6, so this is not an indication of anything! , shame :(
