# Summary
Coordinator.js is the glue that binds StoryAssembler together. This is where all the game configuration variables live, and where all the behaviors related to how wishlists get populated for scenes.

# Settings
These can be found at the top of the Coordinator.js file.

## gameTitle
The name of your game, which is displayed at the top of the title screen in "normal" mode

## interfaceMode
Currently must always be set to "normal". Timeline view will be forthcoming in a future update.

## avatarMode
Can be "normal" or "oneMain"
   * **normal**: The main character gets a large portrait to the left, and up to three characters get portraits to the right of them, with spaces for stats that update live (RPG style).
   * **oneMain**: Display one large portrait to the left of the text, depending on who the speaker is currently.

## showUnavailableChoices
Can be true or false. If true, players can see choices they cannot see due to the current state. If false, those choices are just hidden from them completely.

## scenes
A dictionary of scenes in the game. Format is:
```
"sceneId" : {
   "config" : HanSon.parse(sceneConfigVarName)
}
```
**sceneConfigVarName**: the variable name [you put at the top of this file that links up to your scene's config file](https://github.com/LudoNarrative/StoryAssembler/wiki/Adding-A-New-Scene-To-Coordinator)

## sceneOrder
An array of strings, which are the ids of the scenes you want players to play.
   * In "normal" interfaceMode: When you click Begin, it will play through each scene in the list
   * In "timeline" interfaceMode: Scenes to display in a list for the player to select.

## releaseMode
Can be true or false. If true:
   * will not display "No Path Found" errors, instead ends the scene early with the "fallbackOutro" text specified in the scene's config file 
   * will not display all scenes on title screen in "normal" mode, instead will only display a Begin link.

## recordPlaythroughs
Can be true or false. If true, logs player choices to a Google Spreadsheet. (currently deprecated)

## consoleLogs
An array of strings for which logs to display. Current valid values:
   * StoryAssembler
   * All

## enableDiagnostics
Can be true or false. (deprecated, currently doesn't matter)

## requiredFields
Which fields in fragments are required. As a general rule, just keep as empty array.

## optionalFields
Essentially every field currently in fragments. If you decide to add a new field to fragments, you need to add it in here as well!
