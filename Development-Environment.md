Before you start modding, it's important to get your dev environment set up correctly.

# Directory Structure

There are two main directories that you'll need to know about:

* The game's install directory. For Steam on Windows, this is typically `C:/Program Files (x86)/Steam/steamapps/common/Age of Mythology Retold/`. I'll refer to this as `<aomr_install>/` below.
* Your user data folder. For Steam on Windows, this is usually `C:/Users/<user>/Games/Age of Mythology Retold/<steam id>/`. I'll refer to this as `<user_data>/` below. You can find your `<user_data>/mods` folder by opening the game and going to Mods > Mod Manager > Open Directory, and one directory up from that is your user data folder. 

In the `<user_data>/mods` folder you'll find a `local` and `subscribed` directory. `local` is for your own locally developed mods, and `subscribed` contains mods installed from the store. Create a new directory in `<user_data>/mods/local/` and name it whatever you want your mod to be called.

# Code Editor

Most mod types involve some coding, so get yourself a code editor if you don't have one already. If you're not sure which editor to use, [Visual Studio Code](https://code.visualstudio.com/) is free and a popular choice.

In fact, there's even an extension for VS Code for the XS scripting language that mods use. You can find the extension in `<aomr_install>/vscodeextensionretail.7z`. Unzip this file using [7-zip](https://www.7-zip.org/), then install it in VS Code by clicking Extensions > Install from VSXI... . The extension supports function autocompletion, documentation, and syntax hilighting.

If you're using a different editor and can't install the XS extension, C++ syntax hilighting works well for XS scripts.

# Documentation

There's official documentation for the scripting language in `<aomr_install>/doxygen_retail.7z`. This documentation is auto-generated whenever a new version of the game is released, so it's the most up-to-date reference there is for what functions are available to your scripts. Unfortunately it's a bit incomplete (the devs are too busy building an awesome game). All the functions are there, but they're not all documented.

Hopefully this wiki can fill some of the completeness gaps, but the wiki won't necessarily be fully up to date. So your best bet is to refer to both.

# Resource Manager

You can view, compare, create, and extract AoMR's resources using the [Resource Manager](https://forums.ageofempires.com/t/v-0-7-resource-manager-age-of-myth-retold-bar-extractor/260136).

# Specific Setup

Depending on what type of modding you want to do, you should also set up these config files:

* `<user_data>/config/user.cfg`: Contains general config options. The format of this file is mostly just a list of keys, one per line (though some options also have a value, separated by a space: `key value`).
* `<user_data>/config/user.con`: Contains custom hotkey bindings. The format of this file is a list of mappings, one per line, where each mapping looks like `map(key_binding, scope, action)`. For example `map("control-alt-0", "game", "leaveGame()")` adds a hotkey that leaves the game when you press Ctrl+Alt+0.

The examples below are just suggestions to get you started. Feel free to mix and match them to suit your needs. Also, specific key bindings are given for each hotkey, but these are just examples for easy copy/pasting, and you can change them to whatever you want.

## Random Map Development

`<user_data>/config/user.cfg`:
```
noIntroCinematics
disableAssetPreloading
debugRandomMaps
GenerateRMConstants
```

`<user_data>/config/user.con`:
```
map("control-alt-0", "game", "leaveGame()")
map("control-alt-1", "game", "restartCurrentGame()")
map("control-alt-2", "game", "restartCurrentGameWithSeed(-1)")
map("control-alt-3", "root", "gadgetToggle(\"XSDebugger\")")
map("control-alt-4", "world", "cameraLimit()")
map("control-alt-5", "world", "viewEntireWorld()")
map("control-alt-6", "world", "toggleRMVisualizer()")
```

## Trigger Development

`<user_data>/config/user.cfg`:
```
noIntroCinematics
disableAssetPreloading
debugTriggers
enableTriggerEcho
GenerateTRConstants
```

`<user_data>/config/user.con`:
```
map("control-alt-0", "game", "leaveGame()")
map("control-alt-1", "game", "restartCurrentGame()")
map("control-alt-2", "root", "gadgetToggle(\"XSDebugger\")")
```

## AI Development

`<user_data>/config/user.cfg`:
```
noIntroCinematics
disableAssetPreloading
AIDebug
GenerateAIConstants
runAsFastAsPossible 20
```

`<user_data>/config/user.con`:
```
map("control-alt-0", "game", "leaveGame()")
map("control-alt-1", "game", "restartCurrentGame()")
map("control-alt-2", "root", "gadgetToggle(\"XSDebugger\")")
map("control-alt-3", "aidebug", "AIDebugInfoToggle")
```

## Flag Explanations

`<user_data>/config/user.cfg`:

* `debugRandomMaps`, `debugTriggers`, `AIDebug`: Enables the XS debugger UI. This is the most important option for XS development, because otherwise your scripts will just silently fail without any error messages.
* `noIntroCinematics`, `disableAssetPreloading`: Speeds up game startup.
* `GenerateRMConstants`, `GenerateTRConstants`, `GenerateAIConstants`: Generates a file in `<user_data>/../temp/Logs/` named `Myth*Constants.txt` containing all the global constants available to your script.

`<user_data>/config/user.con`:
* `leaveGame()`: Leaves the current game.
* `restartCurrentGame()`: Restarts the current game with the same seed.
* `restartCurrentGameWithSeed(-1)`: Restarts the current game with a random seed.
* `gadgetToggle("XSDebugger")`: Toggles the XS debugger UI.
* `viewEntireWorld()`: Zooms out to view the entire world. Only works in the editor.
* `cameraLimit()`: Resets the camera.
* `toggleRMVisualizer()`: Toggles RM debug info viewer.