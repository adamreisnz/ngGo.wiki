|[[◄ Quickstart|Quickstart]]|[[Board ►|Board]]|
|---|---:|

The player brings a Go board to life and allows a user to interact with it. It handles user input according to the active player mode, it controls objects being added to and removed from the board, it can load game records and it is used to navigate existing game records.

Unless you want to display a static board position, this is the class you'd use by default.

## HTML
To use the player, you need to create some HTML for the player directive to trigger. In your template, create the desired HTML structure for the board, and then encase it with the player tag:

````html
<player>
    <board coordinates="true"></board>
</player>
````

The player directive will take care of the rest and link the player to the encapsulated board.

## Configuration
The player can be configured in two ways: via attributes on the element, or via the PlayerProvider during the application configuration phase. Attributes on the element will override any settings provided via the PlayerProvider, while settings passed to the PlayerProvider will override any default player settings.

#### Available settings
The following settings are available:

|Setting|Default|Description|
|---------|-----|-----------|
|mode|replay|Sets the initial player mode to the specified mode.|
|tool|move|Sets the initial player tool to activate.|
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

#### Using attributes
Using specific attributes, you can control some of the settings of the player:

````html
<player mode="edit" tool="markup" last-move-marker="circle">
	<board coordinates="true"></board>
</player>
````

The following attributes can be set.

|Attribute|Value|Description|
|---------|-----|-----------|
|mode|_replay, edit, solve_|Sets the initial player mode to the specified mode.|
|tool|_none, move, score, setup, markup_|Sets the initial player tool to activate.|
|variation-markup|_true, false, 1, 0_|Show or hide variation markup on the board.|
|solution-paths|_true, false, 1, 0_|Show or hide solution paths on the board when in solve mode.|
|arrow-keys-navigation|_true, false, 1, 0_|Enable or disable arrow keys navigation.|
|scroll-wheel-navigation|_true, false, 1, 0_|Enable or disable scroll wheel navigation.|
|mark-last-move|_true, false, 1, 0_|Choose whether to mark the last move on the board.|
|last-move-marker|_triangle, circle, square, mark, select, last, happy, sad_|The markup type to use for marking the last move. Can be any valid markup type, but the values specified above are supported by default.|

#### Using the PlayerProvider
Using the PlayerProvider, the player can be configured as follows:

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

## Events
The player emits a variety of events, both events that are triggered by the player and events that are triggered by a user interacting with the player element. By default, the following event listeners are applied to the player HTML element:

keydown, click, mousedown, mouseup, mousemove, mouseout, mousewheel

Additional event listeners can be bound to the player element if needed using the configuration parameter _elementEvents_.
|[[◄ Quickstart|Quickstart]]|[[Board ►|Board]]|
|---|---:|