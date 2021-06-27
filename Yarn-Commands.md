# General

All changes persist until otherwise cleared. Exceptions that are cleared sooner are noted.

Parameters are case insensitive except for specialty one-off commands.

# Variables

`tokens` Number of soul tokens. Remember to use Yarn's pluralization tools.

`wasScarlet` True if the outcome of the last roll was Scarlet.

# Art

`PaintSpeaker(speakerId, portrait)` with aliases `sp(...)` `s(...)`
Sets the current text background and character portrait. Valid ids include `none, izzy, scarlet, sky, house`. Valid portraits include at least `default` and depend on what art assets are available. Usage examples: `<<s none>>`, `<<s izzy>>`, `<<s scarlet leer>>`.

`PaintBackground(backgroundName)`
Sets the layout of elements in the UI. Special layouts include `focus`, `vessel bgImg`.

# Sound

`PlaySound(soundName)`
Plays a sound with the given name.

`PlayMusic(musicName)`
Starts playing the given track on repeat in the background. If a track is playing, it crossfades. Valid tracks include `encounter, creepy, gameover`. The special value `none` will stop any playing track.

# Transitions

`LoadScene(sceneName)`
Unloads the current scene and loads in a new scene. This is for cuts to death / credit scenes. Valid scene names include `GameOver, Credits` (case matters).

`[[NodeName]]` Jumps to node with given name (from Yarn built-ins).

# Miscellaneous

`Spawn(prefab)`
Instantiate the prefab into the scene temporarily. Object is destroyed after line complete. (Not implemented).

`ChangeTokens(delta)`
Adds *delta* tokens to the player's possession. If negative, tokens are removed. Example `<<ChangeTokens -1>>`.

`Vessel()` Controls vessel state.

# Random Encounters (Not Implemented)

`LoadRandomEncounter()`
Unloads the current scene and loads a random scene from the pool.

`AddEncounter(encounterName)`
Makes it possible for a certain encounter to be drawn from the pool.

`RemoveEncounter(encounterName)`
Prevents a certain encounter from being drawn from the pool.