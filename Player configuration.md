|[[◄ Board theme|Board theme]]|[[Player events ►|Player events]]|
|---|---:|

The player can be configured in three ways: via the PlayerProvider during the application configuration phase, via attributes on the HTML element or in real-time via the player API. 

Attributes on the HTML element will override any settings provided via the PlayerProvider, while settings passed to the PlayerProvider will override any default player settings. Not all settings can be configured via attributes.

## Settings
The following player settings are available.

#### General

|Setting|Default|Description|
|---------|-----|-----------|
|mode|replay|Sets the initial player mode to the specified mode.|
|tool|move|Sets the initial player tool to activate.|
|arrow_keys_navigation|true|Enable or disable arrow keys navigation.|
|scroll_wheel_navigation|true|Enable or disable scroll wheel navigation.|
|last_move_marker|last|The markup type to use for marking the last move, or empty for none.|
|variation_markup|true|Show or hide variation markup on the board.|
|variation_children|true|Show variations of successor nodes.|
|variation_siblings|false|Show variations to current node.|

#### Replay mode

|Setting|Default|Description|
|---------|-----|-----------|
|auto_play_delay|1000|Delay in ms between auto-play moves.|

#### Solve mode

|Setting|Default|Description|
|---------|-----|-----------|
|solution_paths|false|Show or hide solution paths on the board when in solve mode.|
|player_color|1|Set the player color.|
|solve_auto_play|true|Use auto-play in solve mode for opponent moves.|
|solve_auto_play_delay|500|Delay in ms between solve mode auto-play moves.|

## Using the PlayerProvider
Using the PlayerProvider, any of the available player settings can be configured as follows:

````javascript
angular.module('MyApp').config(function(
    PlayerProvider
) {
        //Player configuration
        PlayerProvider.setConfig({
            solution_paths: true,
            scroll_wheel_navigation: false
        });
    });
});
````

You can provide settings for any of the player modes using just the PlayerProvider. If you need to explicitly change the default settings of the individual player modes, you can use their respective providers.

## Using attributes
Using attributes, some of the player settings can be configured as follows:

````html
<player mode="replay" tool="move" variation-markup="true">
	<board coordinates="true"></board>
</player>
````

Since attributes can't contain booleans, all boolean value settings can be specified in the attributes as truthy or falsey strings ("true" / "false") or numbers (1 / 0).

The following settings can currently be set using attributes:

|Setting|Attribute|
|-------|---------|
|mode|mode|
|tool|tool|
|last_move_marker|last-move-marker|
|variation_markup|variation-markup|
|solution_paths|solution-paths|

## Using the player API
Some configuration settings can be controlled in real-time using the player API:

````javascript
//Switch player mode
Player.switchMode('solve');

//Switch player tool
Player.switchTool('score');

//Set arrow keys navigation
Player.setArrowKeysNavigation(true);

//Set scroll wheel navigation
Player.setScrollWheelNavigation(false);

//Set the last move marker
Player.setLastMoveMarker('triangle');

//Set variation marking
Player.setVariationMarkup(false, true, false);

//Toggle or explicitly set solution path displaying
Player.toggleSolutionPaths();
Player.toggleSolutionPaths(true);
````

|[[◄ Board theme|Board theme]]|[[Player events ►|Player events]]|
|---|---:|