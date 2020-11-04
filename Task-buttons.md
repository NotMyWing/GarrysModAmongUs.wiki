Task buttons are the primary way with which players interact with your map. They represent the point players must interact with in order to bring up the task completion UI. In GMod Among Us, there are two types of task buttons entities: `func_task_button` (which are made of world brushes), and `prop_task_button` (which use a world model). Which you use will depend on which stage of mapping you're on; it's probably best to start out with `func_task_button` in the early stages of mapping, and move on to `prop_task_button`s when you're ready to prettify your map. Beyond having a model, both entities have the same structure.

## Keyvalues

### Task name (`taskname`)

The internal name of the task this button activates. The task name to use is simply the name of the MoonScript file which implements it. See [the `tasks` directory](https://github.com/NotMyWing/GarrysModAmongUs/tree/master/moon/amongus/gamemode/tasks) for a list of available tasks.

### Area name (`areaname`)

The internal (ie, non-localized) name of the area this button is in. Typically in the form of `area.areaName`. See [the default language file](https://github.com/NotMyWing/GarrysModAmongUs/blob/master/moon/amongus/gamemode/lang/au_default.moon) for all included area names.

### Custom data (`customdata`)

Any custom data the task needs to know about this button. For example, `fuelEngines`' fuel canister should have a custom data of `barrel`, the first engine button should have `pipe1`, and the second engine button should have `pipe2`.

## External resources

- [Among Us tasks](https://among-us.fandom.com/wiki/Tasks)