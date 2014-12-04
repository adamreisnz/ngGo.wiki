|[[◄ Player configuration|Player configuration]]|[[Player control ►|Player control]]|
|---|---:|

The player emits a variety of events, both events that are triggered by the player and events that are triggered by a user interacting with the player element.

## Listening for events
To register a new event listener, use the "on" method of the player and specify the event, a callback function and optionally restrict the event to a certain player mode. Some examples:

````javascript
//Listen for path changes which only fire in replay mode
Player.on("pathChange", function(event, node) {

    //Any comments in this node?
    if (node.comments) {
        $scope.comments = node.comments.join("<br />");
    }
}, PlayerModes.REPLAY);

//Listen for solve mode events
Player.on('solutionFound', function(event, node) {
    $scope.solution = "Solution found :)";
});
Player.on('solutionWrong', function(event, node) {
    $scope.solution = "Wrong solution :(";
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

## Registering additional element events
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