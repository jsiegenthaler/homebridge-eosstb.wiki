**NOTE:** Key Macros are available as of EOSSTB plugin version v2.1.0.

# CURRENTLY UNDER DEVELOPMENT

A Key Macro is a sequence of remote control key presses that can be used to control any function of the set-top box in a similar way to controlling it with the set-top box physical remote control.

Every known key code can be used. Refer to the [KeyEvents wiki page](KeyEvents) for all known key codes.

The default time between each key code is 200ms, but can be set to any delay period with a **wait(milliseconds)** command, example: `wait(1000)` waits for 1000ms (1 second).

Key Macros are particularly useful for selecting channels on the set-top box where no direct selection via a channel number is possible, such as Radio channels.

Note that Key Macros are sent blindly, meaning that the plugin gets no feedback from the set-top box that a previous key press was processed, and receives no status from the set-top box regarding the display of any menus. Therefore, at the beginning of every Key Macro, it is useful to send a few `Escape` (Back) key presses to exit from any currently displayed menu, as well as waiting between each key command.


## Waiting between Key Commands

When using the physical remote control and watching the menu of the set-top box, a person automatically waits until the selection function is displayed or the cursor advances before pressing the next remote control key.

In a key macro, the wait between keys must be specifically instructed, and the `wait()` command is provided for this purpose.

### wait() Command

Waits for the specified time in milliseconds. Defaults to 200ms if no time is provided. The wait time can be specified as any value from 0 to 20000 (0ms to 20000ms, being 0s to 20s), allowing you to set the best wait for the position within the key macro sequence.

Syntax: 

`wait()` waits for the default wait time of 200 milliseconds

`wait(n)` waits for n milliseconds, e.g. wait(50), wait(500), wait(1000), etc.




## Key Codes

Every known key code (also known as key events) can be used. Refer to the [KeyEvents wiki page](KeyEvents) for all known key codes.


## Default Start Up Mode and Channel
The set-top box always starts up in TV mode, with the last used TV channel selected, every when the last used mode was radio. To start the set-top box on a radio channel, the user must turn on the box, wait for it to become ready, and then navigate the menu to select the radio station. For a key macro to turn on the box and navigate to a radio station, the key macro will automatically wait until the box is ready before sending the key macro commands.


## Boot Up from a Key Macro

### Wait for Ready
If the set-top box is turned on as the result of a key macro, the plugin will wait for the set-top box to boot up and be ready before sending the key commands. The set-top box ready state occurs when the current media state changes from STOP to PLAY, a few seconds after boot up.

### Skipping Unnecessary Keys
After a boot up, the set-top box will always play the last used TV channel. Any Escape or wait commands at the start of the key macro (which are used to escape out of any currently displayed menu) are thus not needed, and the plugin automatically skips these keys. This improves the performance of the key macro by avoiding sending of unnecessary keys.


## Key Macro Examples

Please note the following in the examples below:

* The multiple `Escape` keys exit any current on-screen menu, to ensure the macro starts from a known state
* The `wait()` commands (e.g. wait(2000)) allow the screen to redraw before issuing the next command

### Example 1: Selecting the Last Played Radio Station via the Guide (Firmware 4.45 or later)

The last played radio station is always the default selected radio station in the radio channel list. If you only listen to one radio station all the time, then using Last Played Radio will be enough to select it reliably.

The example shown below was prepared using set-top box firmware 4.45 on Sunrise TV in Switzerland. The exact keys required may be different for your firmware version in your country, please check on your set-top box. 

* Firmware v4.45 and later (with Radio button visible in TV guide): 
`Guide Home Right Right OK OK`.

* Firmware v4.44 and earlier (without Radio button visible in TV guide): 
`Home Down Down Down Down Down Down Down Down OK OK`


Adding a few Escapes at the start and an appropriate wait between each key, this becomes the following key macro:

* Firmware v4.45 and later (with Radio button visible in TV guide): 
`Escape Escape Escape Escape Escape wait(500) Guide wait(2500) MediaTopMenu ArrowRight ArrowRight Enter wait(2000) Enter`

* Firmware v4.44 and earlier (without Radio button visible in TV guide): 
`Escape Escape Escape Escape Escape wait(500) MediaTopMenu wait(2500) ArrowDown wait(2000) ArrowDown wait(2000) ArrowDown wait(2000) ArrowDown wait(2000) ArrowDown wait(2000) ArrowDown wait(2000) ArrowDown wait(2000) ArrowDown wait(2000) Enter wait(2000) Enter`



### Example 2: Selecting the Last Played Radio Station via the Menu (Radio must be visible as App in the menu)

You can also access the radio channel list using the menu.

The example shown below was prepared using set-top box firmware 4.45 on Sunrise TV in Switzerland. The exact keys required may be different for your firmware version in your country, please check on your set-top box. 

`Home Right Right OK Down OK OK`.

As a key macro:

`Escape Escape Escape Escape Escape wait(500) MediaTopMenu wait(1000) ArrowRight ArrowRight Enter wait(2000) ArrowDown Enter wait(2000) Enter`



### Example 3: Selecting a specific Radio Station

If you wish to select different radio stations reliably, then you need to select them from their position in the radio channel list. 
When navigating the radio channel list, you need to allow enough time for the channel list to be redrawn on the screen, especially when scrolling past the currently displayed on-screen channels.

The example shown below was prepared using set-top box firmware 4.45 on Sunrise TV in Switzerland. The exact keys required may be different for your firmware version in your country, please check on your set-top box. 

Selecting radio SRF3 in the first position on the 3rd row of the radio channel list:
`Home Down Down Down Down Down Down Down Down OK Down Down Down OK`

Adding a few Escapes at the start and an appropriate wait between each key, this becomes the following key macro:
`Escape Escape Escape Escape Escape wait(500) MediaTopMenu wait(2500) ArrowDown wait(2000) ArrowDown wait(2000) ArrowDown wait(2000) ArrowDown wait(2000) ArrowDown wait(2000) ArrowDown wait(2000) ArrowDown wait(2000) ArrowDown wait(2000) Enter wait(2000) Enter`

