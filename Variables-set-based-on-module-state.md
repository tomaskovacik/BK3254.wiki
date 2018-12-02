Main code should periodically check buffer of serial port communicating with module to catch any event sent from module which define module state(by calling BT.getNextEventFromBT()), here is list of variables and available values and that they mean.

Avalaible variables

 - BTState
 - CallState
 - MusicState
 - PowerState
 - InputSelected
 - MusicMode
 - currentVolume
 - NumberOfSongs
 - CurrentlyPlayingSong
 - CurrentFrequency
 - CurrentPreset

# Getting variable value

All of these variables are accessible from main code, check [code](https://github.com/tomaskovacik/BK3254/blob/master/example/BK3254/BK3254.ino#L377) in example folder:

```c
 if (BTState != BT.BTState) {
    printBTstate();
    BTState = BT.BTState;
  }

  if (CallState != BT.CallState) {
    printCallState();
    CallState = BT.CallState;
  }

  if (MusicState != BT.MusicState) {
    printMusicState();
    MusicState = BT.MusicState;
  }

  if (PowerState != BT.PowerState) {
    printPowerState();
    PowerState = BT.PowerState;
  }

  if (InputSelected != BT.InputSelected) {
    printInputSelected();
    InputSelected = BT.InputSelected;
  }

  if (MusicMode != BT.MusicMode) {
    printMusicMode();
    MusicMode = BT.MusicMode;
  }

  if (CurrentFrequency != BT.CurrentFrequency) {
    printCurrentFreqency();
    CurrentFrequency = BT.CurrentFrequency;
  }

  if (CurrentPreset != BT.CurrentPreset) {
    printCurrentPreset();
    CurrentPreset = BT.CurrentPreset;
  }

  if (currentVolume != BT.currentVolume) {
    printCurrentVolume();
    currentVolume = BT.currentVolume;
}
```
## state of bluetooth

State of bluetooth is indicated by variable BTState which can be one of these:

 - CallInProgress
 - Connected
 - Connecting
 - Disconnected
 - IncomingCall
 - OutgoingCall
 - Pairing

## state of call

State of call is indicated by variable CallState which can be one of these:

 - Busy
 - Idle
 - IncomingCall
 - OutgoingCall

## state of music

State of music is indicated by variable MusicState which can be one of these:

 - Idle
 - Idle
 - Playing

## power state

If module is on or off is indicated by variable PowerState which can be one of these:

 - PowerState
 - PowerState


## selected input

Selected input is indicated by variable InputSelected which can be one of these:

 - AUX
 - BT
 - FM
 - SD
 - USB

## Play mode

Current play mode is indicated by variable ModeOfPlay which can be one of these:

 - RepeatAll
 - RepeatNone
 - RepeatOne

# Current volume level

Current volume is hold in variale  currentVolume, values are from 0 to 15;


# Number of songs

In mp3(USB) or TF (sdcard) mode number of songs on driver/card is in variable NumberOfSongs.

# Number of played song

In mp3(USB) or TF (sdcard) mode number of song currently played is stored in variable CurrentlyPlayingSong.

# Current frequency

In FM mode current tuned freq is stored in variable CurrentFrequency.

# Current Preset

In FM mode, if preset is used to tune radio, this used preset is stored in variable CurrentPreset.

