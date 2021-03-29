<details><summary>
What countries and TV providers does this plugin support?
</summary><br>

> eosstb supports the following countries:
>
> Confirmed Working:
> * BE Belgium: Telenet. The Belgium’s call the DCX960 a Telenet TV-Box.
> * CH Switzerland: UPC Switzerland. The DCX960 is called the UPC TV Box. Also known as the EOSSTB.
> * GB Great Britain: Virgin Media. The DCX960 is called the Virgin TV 360 box, introduced to in August 2020. (this plugin is not for the older Virgin Media TiVo boxes)
> * IE Ireland: Virgin Media. The DCX960 is called the Virgin TV 360 box,
> * NL Netherlands: Ziggo. Here the DCX960 is called the Mediabox Next.

> Testers Wanted:
> * AT Austria: Magenta. The DCX960 is called the Entertain Box 4K.
</details>

<details><summary>
Why can I not enter some characters like +, !, / in channel names?
</summary><br>

> Apple Homekit has character restrictions for accessory and input names:
>
> Apple state that names must:
> * Use only alphanumeric, space, and apostrophe characters.
> * Start and end with an alphabetic or numeric character.
> * Not include emojis.
>
> Testing has showed that some non-alphanumeric characters will be displayed, even when Apply says they are not supported.
> However, you cannot enter these characters in the home app.
</details>

<details><summary>
Why can I not enter short or long channel names names?
</summary><br>

> The Horizon TV platform requires that a device name be between 3 and 14 charatcers long. The plugin will expand the name if shorter than 3 charatcters, and truncate the name if longer than 3 charatcers.
</details>