- [Quick Reference](#quick-reference)
    - [Plugin folders](#plugin-folders)
    - [Skeleton of a plugin definition](#skeleton-of-a-plugin-definition)
    - [Skeleton of a plugin class](#skeleton-of-a-plugin-class)
    - [Builtin plugin targets](#builtin-plugin-targets)
    - [The GalacticConquest class](#the-galacticconquest-class)
      - [Attributes](#attributes)
      - [Methods](#methods)
      - [Events](#events)
    - [The Planet class](#the-planet-class)
# Quick Reference

## Plugin folders

The parent plugin folder is specified in a configuration table that gets passed to DeepCore initializer functions (e.g. `deepcore:galactic { plugin_folder = "my_plugin_folder"}`). 
Plugins are folders inside the parent folder that contain at least a file called `init.lua` that returns a plugin definition as specified in the following section.

## Skeleton of a plugin definition

```lua
require("deepcore/std/plugintargets")
require("eawx-plugins/my-plugin/MyPlugin")

return {
    target = PluginTargets.always(),
    requires_planets = false,
    dependencies = { "another-plugin" },
    init = function(self, ctx, the_other_plugin)
        return MyPlugin(the_other_plugin)
    end
}
```

## Skeleton of a plugin class

```lua
require("deepcore/std/class")

---@class MyPlugin
MyPlugin = class()

function MyPlugin:new(args)
    self.args = args
end

function MyPlugin:update()

end
```

## Builtin plugin targets

| Name       | Parameters            | Description                                                                   |
| ---------- | --------------------- | ----------------------------------------------------------------------------- |
| always     | -                     | Allows a plugin to be updated every frame                                     |
| never      | -                     | Never allows updates. Use this if you want to react to observable events only |
| interval   | number                | Updates the plugin every X seconds                                            |
| story_flag | string, PlayerWrapper | Uses `Check_Story_Flag` to determine if an update is allowed                  |

## The GalacticConquest class

### Attributes

| Attribute   | Type                      | Description                            |
| ----------- | ------------------------- | -------------------------------------- |
| HumanPlayer | PlayerWrapper             | The human player                       |
| Planets     | table<string, Planet>     | Key: Planet name, Value: Planet object |
| Events      | table<string, Observable> | Key: Event name, Value: Event object   |


### Methods

| Method                                          | Return type           | Description                              |
| ----------------------------------------------- | --------------------- | ---------------------------------------- |
| get_all_planets_by_faction(faction)             | table<string, Planet> | Key: Planet name, Value: Planet object   |
| get_number_of_planets_owned_by_faction(faction) | number                | Number of planets owned by given faction |


### Events

| Event name                 | Event Args for listeners | Arg Description                            |
| -------------------------- | ------------------------ | ------------------------------------------ |
| PlanetOwnerChanged         | Planet                   | -                                          |
| GalacticProductionStarted  | Planet, string           | The string represents the object type name |
| GalacticProductionFinished | Planet, string           | The string represents the object type name |
| GalacticProductionCanceled | Planet, string           | The string represents the object type name |
| GalacticHeroKilled         | string                   | The hero type name                         |
| TacticalBattleStarting     | -                        | -                                          |
| TacticalBattleEnding       | -                        | -                                          |


## The Planet class

EawX wraps EaW's planet objects in a custom `Planet` class. `ctx.galactic_conquest.Planets` as well as planets received from its events are all instances of the `Planet` class.

| Methods                              | Return type       |
| ------------------------------------ | ----------------- |
| Planet:get_owner()                   | PlayerWrapper     |
| Planet:get_game_object()             | GameObjectWrapper |
| Planet:get_name()                    | string            |
| Planet:has_structure(structure_name) | boolean           |