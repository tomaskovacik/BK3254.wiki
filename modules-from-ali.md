# IMPORTANT NOTE

take care what module you buy, where are version which did not have support for all features,read description of what you buy, for example here from aliexpress:

<img src="https://raw.githubusercontent.com/tomaskovacik/BK3254/master/bk3254_only_BT.png">

<a href="https://www.aliexpress.com/item/1-pcs-BK3254-Bluetooth-Module-4-1-F6888-Stereo-Audio-Module-FM-Radio-TF-Card-U/32833631256.html">This module at aliexpress</a> works with my breadboard adapter, at least one I buy few months back.

<a href="https://www.aliexpress.com/item/BK3254-Bluetooth-4-1-stereo-audio-module-support-FM-radio-TF-card-U-disk-infrared-remote/32811949610.html">This one</a> has only BT and AUX funtionality, it make poping noise, then module is switching between internaly generated sounds and BT or while swtching from BT to AUX, probably need to use mute pin for muting poweramp, buttons areon ADC, in this PDF:  https://github.com/tomaskovacik/kicad-library/blob/master/library/datasheet/F-6888_bk3254/F-6888_BK3254_datasheet.pdf. I need to state that module which I receive hase these markings: F-6888, V1.2 2016-8-6, so this is not indication of anything!, shame :(

-------------------------
TESTED! SERIAL WORKS!

https://www.aliexpress.com/item/32833631256.html

WORKS AND LOOKS LIKE V1.4 OF FIRMWARE, NO AUDIO WAS TESTE, NO OTHER FUNCTIONS WHERE TESTED ONLY SERIAL

log:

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

HW OVERVIEW:

X1 on left

bottom text:

F-6888

V1.2

2016-8-6

 integrated TF card playback; integrated mobile U disk playback; support for internal LINE-IN; support for internal FM radio.


---------------------------
TESTED! SERIAL WORKS!

https://www.aliexpress.com/item/32960460914.html

WORKS AND LOOKS LIKE V1.4 OF FIRMWARE, NO AUDIO WAS TESTE, NO OTHER FUNCTIONS WHERE TESTED ONLY SERIAL

log:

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

PLAY_M0 //"MPM1" //Single loop (TF/USB disk mode)  correct: PLAY_ONE\n / error: ERR\n; rom firmware 1.4: correct: PLAY_M1 \ n

COM+MPM1

PLAY_M1

AT+MP

 PN: 1234

on pictures is HYT

X1 in the middle

bottom text:

F-6888

V1.2

2016-8-6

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
https://www.aliexpress.com/item/4001132372621.html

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
https://www.aliexpress.com/item/1000005371900.html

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


