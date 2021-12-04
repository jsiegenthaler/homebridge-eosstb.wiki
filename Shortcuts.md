The set-top box state can be read and controlled in the iOS Shortcuts app and in the Home app. I have added as many characteristics as possible to provide for maximum flexibility. The set-top box can be controlled by an individual shortcut, or by an automation, as follows:

## Get: Reading the Current State of the Set-Top Box

<img src="https://github.com/jsiegenthaler/eosstb/blob/master/pics/ShortcutsActions.png" alt="ShortcutsActions" height="400" align="right">

In the Shortcuts app or the Home app, search for **Get the state of HomeName** then select **Get SetTopBoxName Characteristic**, where Characteristic is one of the following supported characteristics:
* **Active**: The set-top box current power state, On or Off. One of 0 (INACTIVE) or 1 (ACTIVE). Note that shortcuts displays `Off` for INACTIVE (instead of 0), and `On` for ACTIVE (instead of 1). See https://developers.homebridge.io/#/characteristic/Active

* **Active Identifier**: The set-top box current selected channel, 0 is the first in the list, 1 the next, and so on. Input 999 is used when the input is unknown. See https://developers.homebridge.io/#/characteristic/ActiveIdentifier

* **Closed Captions**: The set-top box current closed captions state, one of 0 (DISABLED) or 1 (ENABLED). See https://developers.homebridge.io/#/characteristic/ClosedCaptions

* **Configured Name**: The set-top box name. See https://developers.homebridge.io/#/characteristic/ConfiguredName

* **Current Media State**: The set-top box current media state, one of 0 (PLAY), 1 (PAUSE), 2 (STOP), 4 (LOADING) or 5 (INTERRUPTED). LOADING is set when current program is playing at negative speeds (rewind) or positive speeds (fast-forward). See. https://developers.homebridge.io/#/characteristic/CurrentMediaState

* **Input Device Type**: **[COMING DECEMBER 2021]** The set-top box current input device type, to indicate if playing live TV or a recording. One of 1 (TV) for linear TV and the review buffer, and 4 (PLAYBACK) for replay TV or local or network recordings. Other values are not used. See https://developers.homebridge.io/#/characteristic/InUse

* **Input Source Type**: **[COMING DECEMBER 2021]** The set-top box current source type, one of 0 (OTHER) for replay TV, 3 (TUNER) for linear TV, and 10 (APPLICATION) for apps such as Netflix, YouTube. Other values are not used. See https://developers.homebridge.io/#/characteristic/InUse

* **In Use**: **[COMING DECEMBER 2021]** The set-top box current usage state, one of 0 (NOT_IN_USE) or 1 (IN_USE). A set-top box is in use when it is turned on, or when it is turned off and is still recording to the local hard drive (if fitted). Intended as an indicator to show when the set-top box can be disconnected from power without interrupting hard drive recording. See https://developers.homebridge.io/#/characteristic/InUse

* **Name**: The set-top box name as at last restart of Homebridge. See https://developers.homebridge.io/#/characteristic/Name

* **Picture Mode**: The set-top box picture mode, always 1 (STANDARD) unless [customPictureMode](https://github.com/jsiegenthaler/homebridge-eosstb#extra-functions) is active. In customPictureMode: one of  0 (IDLE), 1 (ONGOING_NDVR), 2 (ONGOING_LOCALDVR). See https://developers.homebridge.io/#/characteristic/PictureMode for standard values. DEPRECATED: as of v1.3.0, customPictureMode is replaced by **In Use**. customPictureMode will be removed in a future version.

* **Power Mode Selection**: Menu command sent by the accessory. Cannot be Read, Shortcuts displays `Operation not supported` (this characteristic does not support reading of its state). See https://developers.homebridge.io/#/characteristic/PowerModeSelection

* **Program Mode**: **[COMING DECEMBER 2021]**. The set-top box scheduled recording mode, one of 0 (NO_PROGRAM_SCHEDULED), 1 (PROGRAM_SCHEDULED), or 2 (PROGRAM_SCHEDULED_MANUAL_MODE_). 0 when no recording is scheduled, otherwise 1 when some recording is scheduled (at any time in the future). Useful to indicate if a recording is planned. See https://developers.homebridge.io/#/characteristic/ProgramMode

* **Remote Key**: Remote control keys sent by the Apple TV Remote. Cannot be Read, Shortcuts displays `Operation not supported` (this characteristic does not support reading of its state). See https://developers.homebridge.io/#/characteristic/RemoteKey

* **Sleep Discovery Mode**: The set-top box sleep discovery mode, indicates whether the box can be found when sleeping (powered off). One of 0 (NOT_DISCOVERABLE) or 1 (ALWAYS_DISCOVERABLE). Set by default to 1. See https://developers.homebridge.io/#/characteristic/SleepDiscoveryMode

* **Status Active**: **[COMING DECEMBER 2021]** The set-top box network status. ACTIVE when box is connected to the network and is reachable, or NOT_ACTIVE if the box is not reachable. Useful to indicate if the box is physically powered on and the network is working. One of 0 (NOT_ACTIVE) or 1 (ACTIVE). Note that shortcuts display this characteristic in IF actions as two values: `Is Active` and `Is Not Active`. See https://developers.homebridge.io/#/characteristic/StatusActive

* **Status Fault**: **[COMING DECEMBER 2021]** The set-top box general fault status. NO_FAULT when box is connected to the mqtt service, or GENERAL_FAULT if the backend servers are not reachable or the mqtt service has become disconnected for any reason. Useful to help track mqtt disconnects via automations. One of 0 (NO_FAULT) or 1 (GENERAL_FAULT). Note that shortcuts displays `No` for NO_FAULT (instead of 0), and `Yes` for GENERAL_FAULT (instead of 1). See https://developers.homebridge.io/#/characteristic/StatusFault

* **Target Media State**: The set-top box target media state, one of 0 (PLAY), 1 (PAUSE) or 2 (STOP). See https://developers.homebridge.io/#/characteristic/TargetMediaState

## Set: Controlling the Set-Top Box

<img src="https://github.com/jsiegenthaler/eosstb/blob/master/pics/Shortcuts.png" alt="Shortcuts" height="400" align="right">

### Controlling via the Accessory
In the Shortcuts app or the Home app, search for **Control HomeName** then select **Set SetTopBoxName**
You can only control the items accessible through the Home app tile. Unfortunately, this is an Apple limitation. Hopefully Apple will improve Shortcut’s control in the future. Press and hold to adjust the accessory. Possible controllable items are:

* **Active**: Power state, On or Off. See https://developers.homebridge.io/#/characteristic/Active

* **Active Identifier**: The selected channel, 0 is the first in the list, 1 the next, and so on. See https://developers.homebridge.io/#/characteristic/ActiveIdentifier


### Controlling via the iOS Remote-Control
In the Shortcuts app, search for **Apple TV Remote** then select **Show Remote Control**. 

Running the action **Show remote control for (Apple TV)** will open the iOS remote control. Apple TV is shown to indicate you should select an Apple TV, but you do not have to. Leave the Apple TV input empty, or pass an empty Magic Variable to open the remote control with the last used device selected.