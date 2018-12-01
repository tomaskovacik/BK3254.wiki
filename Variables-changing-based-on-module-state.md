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
    BTState = CallInProgress;
    BTState = Connected;
    BTState = Connecting;
    BTState = Disconnected;
    BTState = Disconnected; //init all values
    BTState = IncomingCall;
    BTState = OutgoingCall;
    BTState = Pairing;

    CallState = Busy;//is this ok?
    CallState = Idle;
    CallState = IncomingCall;
    CallState = OutgoingCall;

    MusicState = Idle;
    MusicState = Idle;	
    MusicState = Playing;

    PowerState = Off; //reset all values:
    PowerState = On;

    InputSelected = AUX;
    InputSelected = BT;
    InputSelected = FM;
    InputSelected = SD;
    InputSelected = USB;

    MusicMode = RepeatAll;
    MusicMode = RepeatNone;
    MusicMode = RepeatOne;

    currentVolume = receivedString.substring(3).toInt();

    NumberOfSongs = receivedString.substring(4).toInt();

    CurrentlyPlayingSong = receivedString.substring(10).toInt();

    CurrentFrequency = 0;

    CurrentPreset = 0;
    CurrentPreset = receivedString.substring(3).toInt();