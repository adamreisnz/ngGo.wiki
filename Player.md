|[[◄ Board theme|Board theme]]|
|---|

The player class brings a Go board to life and allows a user to interact with it. It handles user input according to the active player mode, it controls objects being added to and removed from the board, it can load game records and it is used to navigate existing game records.

Unless you want to display a static board position, this is the class you'd use by default.

## Usage
To use the player, you need to create some HTML for the player directive to trigger. In your template, create the desired HTML structure for the board, and then encase it with the player tag:

````html
<player>
    <board coordinates="true"></board>
</player>
````

The player directive will take care of the rest and link the player to the encapsulated board.

To interact with the player in your application controllers, simply load the Player class as a dependency:

````javascript
angular.module('MyApp')
    .controller('MyController', function($scope, $http, Player) {

    //Get game record data from a remote source
    $http.get('/path/to/sgf/or/jgf').success(function(data) {

        //Load data into the player. It auto detects the format.
        if (Player.load(data)) {

            //Start auto playing the moves
            Player.play();
        }
    });
});
````

## Configuration
The player can be configured in three ways: via the PlayerProvider during the application configuration phase, via attributes on the HTML element or in real-time via the player API. 

Attributes on the HTML element will override any settings provided via the PlayerProvider, while settings passed to the PlayerProvider will override any default player settings. Not all settings can be configured via attributes.

#### Available settings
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

#### Using the PlayerProvider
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

#### Using attributes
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

## Events
The player emits a variety of events, both events that are triggered by the player and events that are triggered by a user interacting with the player element.

#### Listening for events
To register a new event listener, use the "on" method of the player and specify the event, a callback function and optionally restrict the event to a certain player mode. Some examples:

````javascript
//Listen for clicks on the player which will only fire when
//the player is in replay mode.
Player.on("click", function(event, mouseEvent) {

    //Both the player broadcast event and original mouse
    //event are accessible here
    console.log("Clicked on grid coordinates:", event.x, event.y);
}, PlayerModes.REPLAY);

//Listen for path changes
Player.on("pathChange", function(event, node) {

    //Any comments in this node?
    if (node.comments) {
        $scope.comments = node.comments.join("<br />");
    }
}

//Listen for solve mode events
Player.on('solutionFound', function(event, node) {
    $scope.solution = "Solution found :)";
});
Player.on('solutionWrong', function(event, node) {
    $scope.solution = "Wrong solution :(";
});
````

#### HTML element events
The player can also handle HTML element events, like mouse or keyboard events. By default, the following events are registered on the player HTML element: _click, mousedown, mouseup, mousemove, mouseout, mousewheel_. In addition, a global _keydown_ event is registered on the document itself.

Additional element events can be registered if needed using the player method _registerElementEvent_. Once an element event is registered, it will trigger a player event broadcast using the same event name, which you can listen to through the player. 

This approach, rather than binding event listeners to the player element manually, allows the player to inject a broadcast event object with useful additional information, like the grid coordinates involved in a mouse click. It also prevents you from needing to find the player element manually.

Some examples of registering additional element events:

````javascript
//Register double click event on the player element
Player.registerElementEvent('dblclick');

//Listen for the event through the player
Player.on('dblclick', function(event, mouseEvent) {
    console.log('Double clicked on:', event.x, event.y);
});

//Register keyup event on the document
Player.registerElementEvent('keyup', $document);

//Listen for the event through the player
Player.on('keyup', function(event, keyboardEvent) {
    console.log('Keyup event detected, keycode:', keyboardEvent.keyCode);
});
````

|[[◄ Board theme|Board theme]]|
|---|