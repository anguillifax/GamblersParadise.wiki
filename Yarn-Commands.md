# Art

`PaintSpeaker(speakerId, portrait)` `sp(speakerId, portrait)`
Sets the current text background and character portrait.

`PaintBackground(backgroundName)`
Sets the background to the given image.

`PaintLayout(id)`
Sets the layout of elements in the UI.

# Sound

`PlaySound(soundName)`
Plays a sound with the given name.

`PlayMusic(musicName)`
Starts playing the given track on repeat in the background.

`StopMusic()`
Stops the currently playing track, if any.

# Transitions

`LoadScene(sceneName)`
Unloads the current scene and loads in a new scene. This is for cuts to death / credit scenes.

`Jump(nodeName)`
Starts playing the node with the given name.

# Miscellaneous

`Spawn(prefab)`
Instantiate the prefab into the scene temporarily. Destroyed after line complete.

`ChangeTokens(delta)`
Adds *delta* tokens to the player's possession. If negative, tokens are removed.

# Random Encounters 

`LoadRandomEncounter()`
Unloads the current scene and loads a random scene from the pool.

`AddEncounter(encounterName)`
Makes it possible for a certain encounter to be drawn from the pool.

`RemoveEncounter(encounterName)`
Prevents a certain encounter from being drawn from the pool.