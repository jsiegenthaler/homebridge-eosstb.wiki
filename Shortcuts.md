<img src="https://github.com/jsiegenthaler/eosstb/blob/master/pics/ShortcutsActions.png" alt="ShortcutsActions" height="400" align="right">
The set-top box state can be read and controlled in the iOS Shortcuts app and in the Home app. I have added as many characteristics as possible to 
provide for maximum flexibility. Please note that the descriptions below were originally written for iOS 16.x, and have been updated for iOS 26. Older iOS version may have slightly different displayed text.

## Supported Shortcut Actions
The shortcut actions supported for a set-top box accessory are the same as for a TV accessory, and are:


* Get state
* Control Home
* Toggle Accessory or Scene

Shortcut actions are part of the iOS operating system and are thus under the control of Apple. Only Apple can add more actions. Sometimes, Apple removes actions.

To see the available actions, search for **Home** in the Shortcuts app or the Home app. Select the desired action from the displayed list to use it.

### Shortcut Support in iOS 26
Apple has changed the ability to read some accessory characteristics in iOS 18 and iOS 26. The symbols below indicate if the characteristic can be read in iOS 26 shortcuts: 

* ✅: can be read in iOS 26 shortcuts
* ❌: cannot be read in iOS 26 shortcuts (even though the characteristic exists)

The shortcut support notes will be updated in this document at every new iOS major release. The support notes were first added for iOS 26 in March 2026. 

## Action: Get state
Gets the state of a Home accessory.

Displays initially as **Get (Accessory State) in (HomeName)**. Tap on `Accessory State` to select the desired accessory, then select on the displayed characteristic to select it. Supported accessory characteristics for the set-top box are (note the iOS version hint):


#### Active (iOS 26: ✅)
The set-top box current power state, On or Off. One of 0 (INACTIVE) or 1 (ACTIVE). Note that shortcuts displays `Off` for INACTIVE (instead of 0), and `On` for ACTIVE (instead of 1). See https://developers.homebridge.io/#/characteristic/Active

#### Active Identifier (iOS 26: ❌)
The set-top box current selected channel, 0 is the first in the list, 1 the next, and so on. Input 99 is used when the input is unknown. See https://developers.homebridge.io/#/characteristic/ActiveIdentifier

#### Closed Captions (iOS 26: ❌)
The set-top box current closed captions state, one of 0 (DISABLED) or 1 (ENABLED). See https://developers.homebridge.io/#/characteristic/ClosedCaptions

#### Configured Name (iOS 26: ❌)
The set-top box name. See https://developers.homebridge.io/#/characteristic/ConfiguredName

#### Active Channel Id (Custom) (iOS 26: ❌)
The set-top box current selected channel id, normally a text such as SV01234. This is a custom characteristic, available from v2.1.0. Renamed from Current Channel Id to Active Channel Id in v2.4.0. The id is always populated even if the channel is not in the HomeKit accessory channel list. Useful to find the id of any current channel such as Netflix. In Shortcuts, it appears with the name **[Custom](#custom)**.

#### Active Channel Name (Custom) (iOS 26: ❌)
The set-top box current selected channel name. This is a custom characteristic, available from v2.1.0. Renamed from Current Channel Name to Active Channel Name in v2.4.0. The name is always populated even if the channel is not in the HomeKit accessory channel list. In Shortcuts, it appears with the name **[Custom](#custom)**.

#### Current Media State (iOS 26: ✅)
The set-top box current media state, one of 0 (PLAY), 1 (PAUSE), 2 (STOP), 4 (LOADING) or 5 (INTERRUPTED). STOP is set when the set-top box power is off; PAUSE is set when the set-top box has paused a program; PLAY is when the set-top box is playing a program; LOADING is set when current program is playing at negative speeds (rewind) or positive speeds (fast-forward). See. https://developers.homebridge.io/#/characteristic/CurrentMediaState

#### Custom (iOS 26: ❌)
Due to Apple HomeKit restrictions, all custom characteristics appear with the name **Custom** in the Shortcuts app. The Shortcuts app allows you to read the custom characteristics. To identify a custom characteristic in the Shortcuts app, select each in turn and observe the value to determine which custom characteristic it is.

This plugin contains the following custom characteristics: 

* **[Active Channel Id](#active-channel-id-custom)**, which contains the active (current) channel id. From v2.1.0, renamed from Current Channel Id to Active Channel Id in v2.4.0.
* **[Active Channel Name](#active-channel-name-custom)**, which contains the active (current) channel name, as shown on the TV. From v2.1.0, renamed from Current Channel Name to Active Channel Name in v2.4.0.

#### In Use (iOS 26: ✅)
The set-top box current usage state, one of 0 (NOT_IN_USE) or 1 (IN_USE). A set-top box is in use when it is turned on, or when it is turned off and is still recording to the local hard drive (if fitted). Intended as an indicator to show when the set-top box can be disconnected from power without interrupting hard drive recording. Added in v1.3.0. See https://developers.homebridge.io/#/characteristic/InUse

#### Input Device Type (iOS 26: ❌)
The set-top box current input device type, to indicate if playing live TV a recording. One of 0 (1 (TV) for linear TV and the review buffer, 2 (TUNER) for radio stations, and 4 (PLAYBACK) for replay TV or local or network recordings. Other values are not used. Added in v1.3.0. See https://developers.homebridge.io/#/characteristic/InputDeviceType

#### Input Source Type (iOS 26: ❌)
The set-top box current source type, one of 0 (OTHER) for replay TV and radio, 3 (TUNER) for linear TV, and 10 (APPLICATION) for apps such as Netflix, YouTube. Other values are not used. See https://developers.homebridge.io/#/characteristic/InputSourceType

#### Name (iOS 26: ❌)
The set-top box name as at last restart of Homebridge. See https://developers.homebridge.io/#/characteristic/Name

#### Picture Mode (iOS 26: ✅)
The set-top box picture mode, always 1 (STANDARD). See https://developers.homebridge.io/#/characteristic/PictureMode

NOTE: A customPicturemode was previously used together with this characteristic. As of v1.3.0, customPictureMode is replaced by **[In Use](#in-use)**, and as of v2.0.0 customPictureMode has been removed (deprecated).

#### Power Mode Selection (iOS 26: ❌)
Menu command sent by the accessory. For control only. If Shortcuts tries to get the state of this characteristic then the error `Operation is not supported` is displayed. See https://developers.homebridge.io/#/characteristic/PowerModeSelection

#### Program Mode (iOS 26: ✅)
The set-top box scheduled recording mode, one of 0 (NO_PROGRAM_SCHEDULED), 1 (PROGRAM_SCHEDULED), or 2 (PROGRAM_SCHEDULED_MANUAL_MODE_). 0 when no recording is scheduled, otherwise 1 when some recording is scheduled (at any time in the future). Useful to indicate if a recording is planned. Added in v1.3.0. See https://developers.homebridge.io/#/characteristic/ProgramMode

#### Remote Key (iOS 26: ❌)
Remote control keys sent by the Apple Remote. For control only. If Shortcuts tries to get the state of this characteristic then the error `Operation is not supported` is displayed. See https://developers.homebridge.io/#/characteristic/RemoteKey

#### Sleep Discovery Mode (iOS 26: ❌)
The set-top box sleep discovery mode, indicates whether the box can be found when sleeping (powered off). One of 0 (NOT_DISCOVERABLE) or 1 (ALWAYS_DISCOVERABLE). Set by default to 1. See https://developers.homebridge.io/#/characteristic/SleepDiscoveryMode

#### Status Active (iOS 26: ❌)
The set-top box current working status. ACTIVE when the set-top box is working without errors, meaning it is connected to the network and is reachable by mqtt, or NOT_ACTIVE if the box is not reachable by mqtt and cannot be controlled. Useful to indicate if the box is physically powered on and can be controlled by the Home app. Note that the box can only be turned on by the Home app if the `Standby power consumption` is set to `Fast start`, meaning the box stays active always. **Status Active** is visible in the accessory Settings. One of 0 (NOT_ACTIVE) or 1 (ACTIVE). Note that shortcuts display this characteristic in IF actions as two values: `Is Active` and `Is Not Active`. Added in v1.3.0. See https://developers.homebridge.io/#/characteristic/StatusActive

#### Status Fault (iOS 26: ❌)
The set-top box general fault status. NO_FAULT when box is connected to the mqtt service, or GENERAL_FAULT if the backend servers are not reachable or the mqtt service has become disconnected for any reason, meaning that the box cannot be controlled. One of 0 (NO_FAULT) or 1 (GENERAL_FAULT). Note that shortcuts displays `No` for NO_FAULT (instead of 0), and `Yes` for GENERAL_FAULT (instead of 1). Added in v1.3.0. See https://developers.homebridge.io/#/characteristic/StatusFault

#### Target Media State (iOS 26: ✅)
The set-top box target media state, one of 0 (PLAY), 1 (PAUSE) or 2 (STOP). STOP is set when the set-top box power is off; PAUSE is set when the set-top box has paused a program; PLAY is when the set-top box is playing a program. If the set-top box is currently fast-forwarding or rewinding, then the target media state does not change. See https://developers.homebridge.io/#/characteristic/TargetMediaState


## Action: Control Home
<img src="https://github.com/jsiegenthaler/eosstb/blob/master/pics/Shortcuts.png" alt="Shortcuts" height="400" align="right">

Set the state of your home.

Displays initially as **Set Scenes and Accessories in HomeName**. Tap on `Scenes and Accessories` to select the desired accessory.

You can only control the items accessible through the Home app accessory tile. Unfortunately, this is an Apple limitation. Hopefully Apple will improve Shortcut’s control in the future. Press and hold to adjust the accessory. Supported accessory control capabilities for the set-top box are:

#### Active (iOS 26: ✅)
The power button. Power state, On or Off. See https://developers.homebridge.io/#/characteristic/Active

#### Active Identifier (iOS 26: ✅)
The channel list (also known as the input list). The channel is selected through the Home app accessory tile interface, allowing you to select the wanted channel from the displayed channel list. See https://developers.homebridge.io/#/characteristic/ActiveIdentifier

## Action: Toggle Accessory or Scene

Toggles the state of the specified accessory or scene.

Displays initially as **Toggle Accessory or Scene**. Tap on `Choose` to select the desired accessory to toggle.

Toggling a set-top box accessory turns it On when the set-top box is Off, or turns it Off when the set-top box is On.


## Action: Show Remote Control (part of Apple Remote)

Shows the Apple TV remote in Control Centre.

The set-top box can also be controlled by the Apple TV remote. 
In the Shortcuts app, search for the **Remote** action category, then select **Show Remote Control**. 

Running the action **Show remote control for (Apple TV)** will open the Apple TV remote in the Control Centre. `Apple TV` is shown to indicate you should select an Apple TV, but you do not have to. Leave the Apple TV input empty, or pass an empty Magic Variable to open the remote control with the last used device selected.

NOTE: Show Remote Control with no Apple TV selected works in iOS 14, iOS 18 and iOS 26. It does not work in iOS 15/16/17: when running **Show remote control for (Apple TV)** with no Apple TV selected, an error is displayed: `Could Not Run Show Remote Control - An unknown error occurred`