|[[◄ Player configuration|Player configuration]]|[[Player control ►|Player control]]|
|---|---:|

The player emits a variety of events, both events that are triggered by the player and events that are triggered by a user interacting with the player element. 

Event listeners are always supplied with the broadcast event as the first parameter, and depending on the type of event, optionally some additional data as the second parameter. In the case of element events (e.g. click, keydown), the second parameter is always the original event object (e.g. mouseEvent, keyboardEvent).

## Available player events
The following player events are available to listen to:

|Event|Mode|Data|Description|
|-----|-----------|----|-----------|
|settingChange|all|settingName|Fires when a player setting has changed.|
|modeEnter|all|mode|Fires when entering a certain player mode.|
|modeExit|all|mode|Fires before exiting the current player mode.|
|toolSwitch|all|tool|Fires when the player tool has changed.|
|gameLoaded|all|Game|Fires when a game record has successfully loaded.|
|boardReady|all|Board|Fires when a board has been set in the player.|
|boardUpdate|all|GameNode|Fires when the board was updated with new data.|
|pathChange|all|GameNode|Fires when the game path has changed.|
|reachedNode._node-name_|all|GameNode|Fires when a named node is reached.|
|movePassed|all|GameNode|Fires when a pass move is detected in the node.|
|scoreCalculated|all|GameScore|Fires when the game score has been calculated.|
|solutionFound|solve|GameNode|Fires when a correct solution is found.|
|solutionWrong|solve|GameNode|Fires when a wrong solution is found.|
|solutionOffPath|solve|GameNode|Fires when the user has gone off-path.|
|demoStarting|demo|GameNode|Fires when a demo (sequence auto-play) is about to start.|
|demoStarted|demo|GameNode|Fires when a demo has started.|
|demoStopping|demo|GameNode|Fires when a demo is about to stop.|
|demoStopped|demo|GameNode|Fires when a demo has stopped.|

## Listening for events
To register a new event listener, use the `on` method of the player and specify the event and a callback function. Optionally, you can also restrict the event to a certain player mode and specify the scope to listen on.

#### Basic usage
````javascript
//Listen for solve mode events
Player.on('solutionFound', function(event, node) {
    $scope.solution = "Solution found :)";
});
Player.on('solutionWrong', function(event, node) {
    $scope.solution = "Wrong solution :(";
});
````

#### Restricting to certain modes
You can restrict event listeners to only fire when the player is in a certain mode by specifying the mode or an array of modes as the 3rd argument:

````javascript
//Listen for path changes which only fire in replay mode
Player.on("pathChange", function(event, node) {
    if (node.comments) {
        $scope.comments = node.comments.join("<br />");
    }
}, PlayerModes.REPLAY);

//Listen for board updates in demo and solve mode
Player.on("boardUpdate", function(event, node) {
    //Do stuff
}, [PlayerModes.DEMO, PlayerModes.SOLVE]);
````

#### Specifying the scope
You can specify the scope on which the event listeners should be bound. This is useful when you bind your event listeners in a controller which might be fired multiple times. Binding the event listeners to the scope of the controller ensures that it is automatically un-bound when the scope is destroyed.

You can pass the scope as the 3rd argument, or, if you are also restricting the event listener to a particular mode, the 4th argument:

````javascript
//Listen for a setting change on the given scope
Player.on("settingChange", function(event, setting) {
    if (setting == "lastMoveMarker") {
        console.log("The last move marker was changed to", Player.lastMoveMarker);
    }
});

//Listen for a score calculation in edit mode and on the given scope
Player.on("scoreCalculated", function(event, score) {
    $scope.winner = score.winner();
    $scope.blackPoints = score.total(StoneColor.BLACK);
    $scope.whitePoints = score.total(StoneColor.WHITE);
    $scope.blackTerritory = score.get(StoneColor.BLACK, 'territory');
    $scope.whiteTerritory = score.get(StoneColor.WHITE, 'territory');
}, PlayerModes.EDIT, $scope);
````

## De-registering event listeners
To de-register an event listener, you can use the de-registration function which is returned by the Player `on` method. Calling this function will de-register the event listener:

````javascript
//Listen for path changes, but stop listening
//when a certain named node is reached.
var offPathChange = Player.on("pathChange", function(event, node) {
    if (node.name = "someSpecificNode") {
        offPathChange();
    }
    else {
        //Do something
    }
});
````

## HTML element events
The player can also handle HTML element events, like mouse or keyboard events. By default, the following events are registered on the player HTML element: _click, mousedown, mouseup, mousemove, mouseout, mousewheel_. In addition, a global _keydown_ event is registered on the document itself. 

This approach, rather than binding event listeners to the player element manually, allows the player to inject a broadcast event object with useful additional information, like the grid coordinates involved in a mouse click. It also prevents you from needing to find the player element manually.

#### Listening for element events
You can listen for these events as you would for regular player events:

````javascript
//Listen for clicks on the player
Player.on("click", function(event, mouseEvent) {

    //Both the player broadcast event and original mouse
    //event are accessible here. The player event contains
    //additional information, like grid or drag coordinates.
    console.log("Clicked on grid coordinates:", event.x, event.y);
});
````

#### Registering additional element events
Additional element events can be registered if needed using the player method _registerElementEvent_. Once an element event is registered, it will trigger a player event broadcast using the same event name, which you can listen for through the player:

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

|[[◄ Player configuration|Player configuration]]|[[Player control ►|Player control]]|
|---|---:|