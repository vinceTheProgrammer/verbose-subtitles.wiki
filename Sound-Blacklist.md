# Sounds Blacklist

The sound blacklist simply checks if the ID of the sound being played contains any string in the blacklist. If a sub-string of the ID has been matched to a string in the blacklist, the subtitle is not displayed. Therefore, it is trivial to blacklist both specific sounds or large groups of sounds.

## Examples

`minecraft:block.sand.step` - will block the single set of sound variations that play when you walk on sand.

`minecraft:block` - will block all block related sounds.

`minecraft` - will block all sounds under the minecraft namespace.