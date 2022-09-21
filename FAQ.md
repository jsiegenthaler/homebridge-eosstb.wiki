<details><summary>What countries and TV providers does this plugin support?</summary><br>

> The eosstb plugin supports the following countries:
>
> * BE Belgium: Telenet. The Belgium’s call the DCX960 a Telenet TV-Box. Telenet has also released a HUMAX 2008C-STB-TN in March 2022.
> * CH Switzerland: Sunrise Switzerland. The DCX960 is called the Sunrise TV Box. Also known as the EOSSTB.
> * GB Great Britain: Virgin Media. The DCX960 is called the Virgin TV 360 box, introduced in August 2020. (this plugin is not for the older Virgin Media TiVo boxes)
> * IE Ireland: Virgin Media. The DCX960 is called the Virgin TV 360 box,
> * NL Netherlands: Ziggo. Here the DCX960 is called the Mediabox Next.

> Testers Wanted:
> * AT Austria: Magenta. The DCX960 is called the Entertain Box 4K.
</details>

<details><summary>What set-top boxes does this plugin support?</summary><br>

> The ARRIS DCX960 and the HUMAX 2008C-STB-TN (released March 2022). The DCX960 has been seen in two variants: a slim variant, without an internal hard drive, and a "fat" or taller variant, which contains a 1TB hard drive. Both work. You can view the internals of a DCX960 here: https://www.youtube.com/watch?v=6isteKO4zxI&t=586s . The HUMAX 2008C-STB-TN was first seen in Telenet Belgium in March 2022.
</details>

<details><summary>Why can I not use this plugin on the Virgin TV V6 box? It is also a DCX960.</summary><br>

> The TiVo software on the Virgin TV V6 box (which is also a DCX960) uses a completely different network control mechanism, which is not compatible with this plugin. If you have a DCX960 running TiVo software, you can update it to the TV 360 software by contacting Virgin Media, see their [TV 360 upgrade page](https://www.virginmedia.com/shop/customer/virgin-tv-360-upgrade)
</details>

<details><summary>Why can I not enter short or long channel names?</summary><br>

> The Horizon TV platform requires that a set-top box name be between 3 and 14 characters long. The eosstb plugin will expand the name if shorter than 3 characters, and truncate the name if longer than 14 characters.
</details>

<details><summary>How many favorite channels can I display on my iOS device?</summary><br>

> Between 3 and 95. The Horizon TV platform requires that you have a minimum of 3 channels in a favorite channel list. Apple HomeKit limits the maximum amount of services per accessory to 100, of which only 95 can be made available as channels in the eosstb plugin (as the other services are used for control of the accessory).
</details>

<details><summary>How do I display the Apple TV Remote on my iOS device?</summary><br>

> To access the Apple TV Remote, open your Control Center by swiping down from the top (newer iPhones and iPads) or up from the bottom of the screen (older iPhones). If you do not see the remote-control icon, you will need to activate it in **Settings** > **Control Centre** and ensure that the Apple TV Remote is in the list of **INCLUDED CONTROLS**. Make sure you select the correct device from the drop-down list at the top of the Apple TV Remote:
</details>

<details><summary>Why do I get the error "Failed to create session - try again later: 500 Internal Server Error"?</summary><br>

> The eosstb plugin uses the same connection as the web app. This error appears if the web app or the iOS app are running. Close the web app and the iOS app and try again.
</details>

<details><summary>Why can I not log on to Telenet? I get an error "location url empty!" in the Homebridge logs</summary><br>

> In September 2022, Telenet changed their logon methods. Older logons using usernames like “a00####” no longer work. You must use an email for your Telenet account username. Please use the Telenet TV app to update your username to an email address.
</details>
