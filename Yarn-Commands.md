# Art

`PaintSpeaker(speakerId, portrait)`
Sets the current text background and character portrait.

`PaintBackground(backgroundName)`
Sets the background to the given image.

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

# Vessel Roll

To roll the vessel, we need need to set a large number of options first. Once
these options are set, call `BeginRoll()` to actually start the roll.

`ConfigScarletText(text)`
`ConfigSkyText(text)`
Sets the text explanation of what will happen in each outcome.

`ConfigOutcomes(scarletOutcome, skyOutcome)`
Sets where to go once the vessel roll is complete.

`ConfigRebukes(towardScarlet, towardSky)`
The player can choose to alter the vessel. If this occurs, then the script with
the given name will be played. This config is optional.

`BeginRoll()`
Uses configured options to start the vessel roll.

# Miscellaneous

`ChangeTokens(delta)`
Adds *delta* tokens to the player's possession. If negative, tokens are removed.

`SetFlag(flagName)`
Makes note that a certain event came true. [Phase 2]

`IsABC()`
Checks if condition ABC is true. [Phase 2]

# Random Encounters 

[Phase 2]

`LoadRandomEncounter()`
Unloads the current scene and loads a random scene from the pool.

`AddEncounter(encounterName)`
Makes it possible for a certain encounter to be drawn from the pool.

`RemoveEncounter(encounterName)`
Prevents a certain encounter from being drawn from the pool.