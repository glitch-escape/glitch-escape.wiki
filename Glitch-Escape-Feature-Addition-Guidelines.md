New game features (ie. new game mechanic, menu system, interactivity, cutscenes, new enemy type or behavior, etc) should always have feature additions made in a self-contained branch + PR that we can use to check all file changes.

### Branch Names

Should contain `a-z` and `-` characters only.

### Test scenes

You should ALWAYS add a dedicated test scene for any new feature / to test that feature in isolation.

This scene should follow the `PascalCase` naming convention, and should generally be named `<YourFeature>Test.unity`.

### Prefab updates

The player rig prefab exists as an easy, modular way to drop in a working player, camera, UI, etc., instance into any scene. Any feature that you add that should work across all scenes should modify this prefab.

Any feature that adds a new object type / mechanic / etc., should add one or more new prefabs in `Assets/GlitchEscape/Prefabs` that we can drag / drop into any scene, and these should follow the `PascalCase` naming convention.

New features, and feature changes must be tested ACROSS ALL SCENES.

Specifically:

* features that add a new system or update it MUST add the system to all scenes (ie. add or change the player rig prefab)
* this must be tested across all scenes
* you should add if / else branches and/or get automatic dependencies using eg. `GameObject.FindObject(s)OfType<T>` to prevent null reference errors

In short: new prefabs you've added must work across all scenes and should generally be drag and drop, have minimal configuration needed, and work / not cause errors even if they aren't configured.