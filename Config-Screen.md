# Available Settings
| Setting           | Description                                                 |
|-------------------|-------------------------------------------------------------|
| Enabled           | If enabled, mod will override vanilla subtitle behavior.    |
| Show Sound ID     | If enabled, subtitles will include the ID of the sound.     |
| Show Sound Displayname     | If enabled, subtitles will include the display name of the sound. (the subtitle text shown with default subtitle behavior)     |
| Show Sound Volume | If enabled, subtitles will include the volume of the sound. |
| Show Sound Pitch  | If enabled, subtitles will include the pitch of the sound.  |
| Show Sound Variant | If enabled, subtitles will include the variant of the sound.  |
| Show Sound Position| If enabled, subtitles will include the position of the sound.  |
| Label | Each subtitle property (id, volume, pitch, etc) has this setting. See below for more information. |
| Label Style | Each subtitle property (id, volume, pitch, etc) has this setting. See below for more information. |
| Log Subtitles To File   | Sets whether all subtitles handled by Verbose Subtitles will be logged to a file. See below for more information.      |
| Sound Blacklist   | Sets which sounds will not be displayed in subtitles.       |

# Label
Each subtitle property can have its own label, which is the text that prefixes that corresponding subtitle property. For example, if you set the label for Sound ID to "wow", the sound ID "minecraft:block.sand.step" would be prefixed as "wowminecraft:block.sand.step" when displayed.

# Label Style
Each subtitle property can have its own label, and each label can have its own style. Labels can be formatted with any combination of obfuscated, bold, strikethrough, underline, or italic. Any color can be set by inputting the desired hex color. 

# Log Subtitles To File
All subtitles handled by Verbose Subtitles can be logged to a file named "verbose-subtitles-log.txt" at the root of your .minecraft folder (this may change to a new location in the future). The file will appear once at least one subtitle has been handled by Verbose Subtitles.