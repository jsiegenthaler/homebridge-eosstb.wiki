# Controlling your EOSSTB Set-Top-Box using the Home App or the Eve App

Both the Apple Home app and the Eve app can control the set-top box. The accessory characteristics that can be controlled, and how they are controlled, varies by app.

## Turn On or Off (Active):
Turning the set-top box on or off can be done three different ways:
* 🏠 **Home** app: Tap the left side of the Home accessory tile. This turns the set-top box on or off directly.
* 🏠 **Home** app: Tap the right side of the Home accessory tile to open the accessory. Then tap the big power button at the top to turn on the TV.
* 👩 **Eve** app: Open the accessory and locate the TELEVISION section. Set Active to ON or OFF to turn the set-top box on or off directly.
* Apple Remote: tap the ⌽ power button (top right). This turns the set-top box on or off directly.

## Change Channels (Active Identifier)
* 🏠 **Home** app: Tap the right side of the Home accessory tile to opens the accessory. Then select the desired channel from the list. The command to change channel is sent shortly after the channel has been selected in the list. You do not need to close the accessory to change channel.
* 👩 **Eve** app: Open the accessory and locate the TELEVISION section. Use the Active Identifier slider to select a channel number. Note that the Eve app does not provide for fine channel control, and allows you so select illogical channels. This is an issue that Eve needs to fix in their app.
* 📱 **Apple Remote**: Tap the up or down navigation buttons.

## Set Visibility of a Channel (Target Visibility State & Current Visibility State)
Visibility controls whether the channel is visible in the Apple Home App channel selector. The visibility state is supported by the Apple Home app, but not by Eve, however Eve allows you to set the value. Changing visibility can be done in the Home app or in the Eve app.
* 🏠 **Home** app: Open the accessory settings and scroll down to the Inputs section. Tap the round tick button at the left of the desired input (channel) name. Ticked = shown, not ticked = hidden. The change occurs immediately.
* 👩 **Eve** app: Open the accessory and locate the desired channel. The Current Visibility State shows the current state: 1 (hidden) or 0 (shown). To change the visibility, use Target Visibility State to set to 1 (hidden) or 0 (shown). In a few seconds the Current visibility State will show the value you selected.

## Change the Set-Top Box Name
The name of the set-top box can be customised in the Home app, and is stored in the set-top box. The plugin will enforce minimum and maximum length of the accessory name.
* 🏠 **Home** app: Open the accessory settings and edit the accessory name. 
* 👩 **Eve** app: Open the accessory and eedit the accessory name.

## View the TV Settings Menu
The set-top box settings menu can be accessed directly from the accessory settings in the Home app.
* 🏠 **Home** app: Open the accessory settings and scroll down to the View TV Settings button. Tap to execute a key macro to navigate to the Settings page of the set-top box menu.
* 👩 **Eve** app: Not supported.

## Control the Volume
The TV's audio volume can be changed with the buttons on the Apple Remote.
* 🏠 **Home** app: No direct control. Use the Apple Remote to control the volume.
* 👩 **Eve** app: No direct control.
* 📱 **Apple Remote**: Press the Volume Up and Volume Down buttons on the side of the iPhone or iPad.

## Mute the Audio
The TV's audio can be muted and unmuted with the Mute button on the Apple Remote. On many TVs, if the TV audio is muted, changing the volume will unmute the audio.
* 🏠 **Home** app: No direct control. Use the Apple Remote to mute the audio.
* 👩 **Eve** app: Open the room containing the set-top box. Locate the speaker 🔈 with the same name as the set-top box. Alternatively, Open the accessory and locate the SPEAKER section. Setting Speaker to OFF or ON toggles the Mute accordingly. Note: the plugin can only track the mute state set by HomeKit, which might not track the same state as the TV is you use the TV's physical remote to mute or unmute.
* 📱 **Apple Remote**: Tap the Mute button.

## Set Picture Mode
Picture Mode is designed to change the picture settings to optimise them for TV, Computer, Gaming, etc.
Whilst this can be controlled with the Eve app, the set-top box has no capability of changing the TV's picture mode. This might be repurposed in the future for some other function.
* 🏠 **Home** app: No direct control capability.
* 👩 **Eve** app: Open the accessory and locate the TELELVISION section. Set the Picture Mode with the up and down arrows.

## Enable Subtitles (Closed Captions)
Closed Captions are also known as subtitles, and this function is implemented and does control the closed captions on the set-top box.
* 🏠 **Home** app: No direct control capability.
* 👩 **Eve** app: Open the accessory and locate the TELELVISION section. Set the Closed Captions (subtitles) on or off with the 0 and 1 buttons.

## Send a Remote Key
The remote keys are the keys on the remote control. These are all implemented.
* 🏠 **Home** app: No direct control capability, use the Apple Remote instead.
* 👩 **Eve** app: Open the accessory and locate the TELELVISION section. Set the Remote Key to the key you wish to send. Note that this is not a very practical implementation in the Eve app.
* 📱 **Apple Remote**: Can send all displayed keys.

## Set Target Media State
The target media state is the intended media state, and supports Play, Pause and Stop. On a set-top box, only Play and Pause exist. Pause has the same function as Stop. These are all implemented.
* 🏠 **Home** app: No direct control capability, use the Apple Remote instead.
* 👩 **Eve** app: Open the accessory and locate the TELELVISION section. Set the Target Media State to one of 0 Play ▶️, 1 Pause ⏸️, or 2 Stop ⏹️. Note that this is not a very practical implementation in the Eve app.
* 📱 **Apple Remote**: Tap the Play/Pause ⏯️ button to set Play or Pause directly

## Remote Control
Open the Apple Remote from the Control Center.
* 📱 **Apple Remote**: All buttons will work as expected. You can customise the buttons if desired. Note: Volume and Mute controls require an extra setup. For Samsung TVs, you can use samsungctl to control Volume and Mute.

