KeyEvents are also often referred to as Key Codes.

## Key Macros
You can send a sequence of keys as a Key Macro (from v2.1.0). See the [Wiki Key Macro page](Key-Macros) for full details

## Known Keys
A collection of known key commands that control the set-top box via mqtt. You can use these to change the remote key mappings of the eosstb plugin if you wish. 

Note that the standard Apple TV Remote is limited and does not provide buttons for all possible commands. You can map different commands for single or double tap of the remote buttons.

The list of keys below are listed in approximately the same order as the physical set-top box remote control layout.

### Power

* **Power**: Power toggle. Turns the system on or off. Same as the **[Power]** button on the top of the set-top box remote

* **Standby**: Explicit standby. To be tested

* **WakeUp**: Wake from standby. To be tested

### Media Playback

* **MediaPlay**: Starts playing the currently paused or stopped program

* **MediaPause**: Toggles between Pause and Play of the currently playing program. Same as the **[>||]** (Play/Pause) button on the set-top box remote

* **MediaPlayPause**: Toggles between Pause and Play of the currently playing program. Same as the **[>||]** (Play/Pause) button on the set-top box remote

* **MediaStop**: Stops the currently playing program

* **MediaRecord**: Starts recording the currently playing program. Same as the **[o]** (Record) button on the set-top box remote

* **MediaFastForward**: Fast-forwards the currently playing program. Same as the **[>>]** (FastForward) button on the set-top box remote

* **MediaRewind**: Rewinds the currently playing program. Same as the **[<<]** (Rewind) button on the set-top box remote

* **MediaTrackNext**: Next track/episode. To be confirmed

* **MediaTrackPrevious**: Previous track/episode. To be confirmed

### Channel / Navigation

* **ChannelUp**: Move up the channel list by one channel, same as the **[/\\]** (Channel Up) button on the set-top box remote

* **ChannelDown**: Move down the channel list by one channel, same as the **[\\/]** (Channel Down) button on the set-top box remote

* **MediaTopMenu**: Displays the top menu page (home page) on the TV. Same as the **[Home]** button on the set-top box remote

* **Guide**: Displays the **TV GUIDE** page on the TV. Same as the **[Guide]** button on the set-top box remote

* **Help**: Displays the **SETTINGS INFO** page on the TV, allowing you to access settings quickly

* **Info**: Displays the **INFO** screen on the TV showing info about the current TV program

* **ContextMenu**: Displays a context menu on the current TV program. Same as the **[...]** (Options) button on the set-top box remote

* **NextUserProfile**: Displays the profiles and moves to the next profile. Same as the **[Profile]** button on the right side of the set-top box remote

* **TV**: Goes back to live TV or the last viewed TV channel. Same as the **[TV]** button on the set-top box remote

* **Teletext**: Displays the Teletext screen on channels that support Teletext

* **Subtitle**: Toggle subtitles. To be tested

* **AudioTrack**: Cycle audio tracks. To be tested

### UI Navigation (arrow keys)

* **ArrowUp**, **ArrowDown**, **ArrowLeft**, **ArrowRight**: the navigation arrow buttons on the set-top box remote

* **Enter**: the **[OK]** button on the set-top box remote

* **Backspace**: Back. To be confirmed

* **Escape**: Escapes (exits) out of any current menu on the TV. Same as the **[⮌]** (Back) button on the set-top box remote



### Colour Buttons

* **Red**, **Green**, **Yellow**, **Blue**: The four coloured buttons found on GB and IE remote controls, to access special TV functions

* **ColorF0Red**, **ColorF1Green**, **ColorF2Yellow**, **ColorF3Blue**: To be confirmed

### Digit Keys

* **0-9**: The 10 numbers **[1]**, **[2]**, **[3]**, **[4]**, **[5]**, **[6]**, **[7]**, **[8]**, **[9]**, **[0]** on the number keypad on the remote control. Used to directly access channels.

* **Digit0** - **Digit9**: To be confirmed


## Unknown Keys
If you know of the KeyEvents for these keys, please let me know:
* VoiceControl - the remote control button to activate voice control
