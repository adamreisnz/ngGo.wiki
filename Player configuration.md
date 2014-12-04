|[[◄ Board theme|Board theme]]|[[Player events ►|Player events]]|
|---|---:|

The player can be configured in three ways: via the PlayerProvider during the application configuration phase, via attributes on the HTML element or in real-time via the player API. 

Attributes on the HTML element will override any settings provided via the PlayerProvider, while settings passed to the PlayerProvider will override any default player settings. Not all settings can be configured via attributes.

## Settings
The following player settings are available:

|Setting|Default|Description|
|---------|-----|-----------|
|defaultMode|replay|Sets the initial player mode to the specified mode.|
|defaultTool|move|Sets the initial player tool to activate.|
|arrowKeysNavigation|true|Enable or disable arrow keys navigation.|
|scrollWheelNavigation|true|Enable or disable scroll wheel navigation.|
|lockScroll|true|Disable window scrolling when scrolling player.|
|markLastMove|true|Choose whether to mark the last move on the board.|
|lastMoveMarker|last|The markup type to use for marking the last move.|
|allowDisplayInstructions|true|Allow display instructions from the game record to overwrite global settings.|
|variationMarkup|true|Show or hide variation markup on the board.|
|variationChildren|true|Show variations of successor nodes.|
|variationSiblings|false|Show variations to current node.|
|solutionPaths|false|Show or hide solution paths on the board when in solve mode.|
|autoPlayDelay|1000|Delay in ms between auto-play moves.|
|solveAutoPlay|true|Use auto-play in solve mode for opponent moves.|
|solveAutoPlayDelay|500|Delay in ms between solve mode auto-play moves.|
|elementEvents|[]|Additional event listeners to apply on the player HTML element.|

## Using the PlayerProvider
Using the PlayerProvider, any of the available player settings can be configured as follows:

````javascript
angular.module('MyApp').config(function(
    PlayerProvider
) {
        //Player configuration
        PlayerProvider.setConfig({
            arrowKeysNavigation: true,
            scrollWheelNavigation: false
        });
    });
});
````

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
|defaultMode|mode|
|defaultTool|tool|
|arrowKeysNavigation|arrow-keys-navigation|
|scrollWheelNavigation|scroll-wheel-navigation|
|markLastMove|mark-last-move|
|lastMoveMarker|last-move-marker|
|variationMarkup|variation-markup|
|solutionPaths|solution-paths|

#### Using the player API
Some configuration settings can be controlled in real-time using the player API:

````javascript
//Switch player mode
Player.switchMode('solve');

//Switch player tool
Player.switchTool('score');

//Toggle or explicitly set arrow keys navigation
Player.toggleArrowKeysNavigation();
Player.toggleArrowKeysNavigation(true);

//Toggle or explicitly set scroll wheel navigation
Player.toggleScrollWheelNavigation();
Player.toggleScrollWheelNavigation(true);

//Toggle or explicitly set last move marking
Player.toggleMarkLastMove();
Player.toggleMarkLastMove(true);

//Set the last move marker
Player.setLastMoveMarker('triangle');

//Toggle or explicitly set variation marking
Player.toggleVariationMarkup();
Player.toggleVariationMarkup(false);

//Toggle or explicitly set solution path displaying
Player.toggleSolutionPaths();
Player.toggleSolutionPaths(true);
````

## Modes and tools
To make it easier to specify player modes and tools, you can make use of the pre-defined constants PlayerModes and PlayerTools. They contain all the standard modes and tools available. All you need to do, is include them as a dependency in your controllers:

````Javascript
angular.module('MyApp')
    .controller('MyController', function(Player, PlayerModes, PlayerTools) {

    //Set mode and tool
    Player.switchMode(PlayerModes.EDIT);
    Player.switchTool(PlayerTools.MARKUP);
});

````

|[[◄ Board theme|Board theme]]|[[Player events ►|Player events]]|
|---|---:|