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
The wait command can accept different parameters: a numeric time in milliseconds, to wait for the specified time, or a keyword 'ready', which waits for the set-top box to be ready.

### Wait for Time

Waits for the specified time in milliseconds. Defaults to 200ms if no time is provided. The wait time can be specified as any value from 0 to 20000 (0ms to 20000ms, being 0s to 20s), allowing you to set the best wait for the position within the key macro sequence.

Syntax: 

`wait()` waits for the default wait time of 200 milliseconds

`wait(n)` waits for n milliseconds, e.g. wait(50), wait(500), wait(1000), etc.

### Wait For Ready

Waits for the set-top box to become ready to accept remote control key commands. This is needed directly after a power-on event, as the set-top box takes some seconds to boot up. 

If the box is already running, no wait occurs. If the box is still booting up, the plugin will wait until the box reports it is ready (current media state is no longer STOP) before issuing the next key command. If the box never reports it is ready, the wait command waits for a maximum of 30 seconds.

Syntax: 

`wait(ready)` to wait until the set-top box is ready, or maximum 30 seconds

Special Note:

The set-top box always starts up in TV mode, with the last used TV channel selected, every when the last used mode was radio. To start the set-top box on a radio channel, the user must turn on the box, wait for it to become ready, and then navigate the menu to select the radio station. For a key macro to turn on the box and navigate to a radio station, the key macro must also wait until the box is ready to accept commands. For this reason, it is good to use a `wait(ready)` command as the first command in any key macro.


## Key Codes

Every known key code can be used. Refer to the [KeyEvents wiki page](KeyEvents) for all known key codes.



## Examples

### Example 1: Selecting the Last Played Radio Station (Set-top box Firmware v4.45)

Using set-top box firmware 4.45 on Sunrise TV in Switzerland, the remote control key sequence for selecting the last played radio station is as follows (other countries may be different):

`Guide Home Right Right OK OK`.

As a Key Macro, adding a few Escapes at the start and an appropriate wait between each key, this becomes

`wait(ready) Escape Escape Escape Guide wait(3000) MediaTopMenu wait(3000) ArrowRight wait(3000) ArrowRight wait(3000) Enter wait(3000) Enter`

* The `wait(ready)` command waits for the set-top box to become ready, e.g.: after turning on. This is needed if storing the Last Played Radio as a scene.
* The `Escape` key presses exit any current on-screen menu
* The `wait(3000)` commands allow the screen to redraw before issuing the next command


### Example 1: Selecting the Last Played Radio Station (Set-top box Firmware v4.44)

Using set-top box firmware 4.44 on Sunrise TV in Switzerland, the remote control key sequence for selecting the last played radio station is as follows (other countries may be different):

`Home Down Down Down Down Down Down Down Down OK OK` which is Home, 8 x Down arrow, then 2 x OK.

As a Key Macro, this becomes

`MediaTopMenu ArrowDown ArrowDown ArrowDown ArrowDown ArrowDown ArrowDown ArrowDown ArrowDown Enter Enter`

However, a wait is needed after each key press to allow the screen to redraw, and it is always good to send a few `Escape` key presses to exit any current on-screen menu. The following has shown to be reliable:

`Escape Escape Escape MediaTopMenu wait(3000) ArrowDown wait(5000) ArrowDown wait(5000) ArrowDown wait(5000) ArrowDown wait(5000) ArrowDown wait(5000) ArrowDown wait(5000) ArrowDown wait(5000) ArrowDown wait(5000) Enter wait(3000) Enter`

If the wait is too short, the set-top box misses some key presses. Increasing the wait time helps.

If you wish to use the Last Played Radio key macro in a scene, you must add a `wait(ready)` command at the start:

`wait(ready) Escape Escape Escape MediaTopMenu wait(3000) ArrowDown wait(5000) ArrowDown wait(5000) ArrowDown wait(5000) ArrowDown wait(5000) ArrowDown wait(5000) ArrowDown wait(5000) ArrowDown wait(5000) ArrowDown wait(5000) Enter wait(3000) Enter`



### Example 3: Selecting a specific Radio Station
Lorem ipsum, _Coming soon_