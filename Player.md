|[[◄ Board|Board]]|[[Constants ►|Constants]]|
|---|---:|

The two main classes you interact with in ngGo are the [[Board]] and [[Player]] classes.

The Player class brings a Go board to life and allows a user to interact with it. It handles user input according to the active player mode, it controls objects being added to and removed from the board, it can load game records and it is used to navigate existing game records.

Please note that the Player class is a singleton, and that you can only have one player active at a time.

## Directive
The player has an associated directive which links the player HTML element to the Player class. To trigger the directive and automatically link it to an encapsulated board, create the desired HTML structure for your board, and encase it with the `player` tag:

````html
<player>
    <board coordinates="true"></board>
</player>
````

The board directive will link its Board instance to the Player automatically if it finds the Player in the parent scope.

## Interaction
To interact with the player in your application controllers, simply load the Player class as a dependency and interact with it directly. To access the board instance the player is wrapped around, use `Player.board`:

````javascript
angular.module('MyApp')
    .controller('MyController', function($scope, $http, Player) {

    //Get game record data from a remote source
    $http.get('/path/to/sgf/or/jgf').success(function(data) {

        //Load data into the player. It auto detects the format.
        if (Player.load(data)) {

            //Interact with the board
            Player.board.toggleCoordinates();

            //Start auto playing the moves
            Player.play();
        }
    });
});
````

####Load order
Note that if you apply controllers directly onto HTML elements which contain the `player` and `board` tags, the board instance may not be ready yet when your application controller fires. This is because Angular fires the controller function first, before loading any containing directives. This problem can be circumvented in two ways however. 

You can either use state controllers (e.g. [[ui-router|https://github.com/angular-ui/ui-router/wiki]]) with partial templates. Using those, the directives are actually loaded before the state controllers are called, so your board instance will be ready by the time Angular executes the controller. 

Alternatively, you can listen for the `boardReady` event in your controller, which the Player class fires as soon as a Board instance has been set:

````javascript
angular.module('MyApp')
    .controller('MyController', function($scope, Player) {

    //It's safe to load game data any time, as the player can
    //process this immediately and will only draw it on the
    //board once it's been linked:
    Player.load(sgfData);

    //But for interaction with the board, you might have to
    //wait for the board to be ready:
    Player.on('boardReady', function(event, board) {
        Player.board.toggleCoordinates();
    });
});
````

Note that you shouldn't use this approach in state controllers, as you might miss the `boardReady` event because by the time it's registered on the player, it has already fired.

## Configuration
For details on how to configure the Player, see [[Player configuration]].

|[[◄ Board|Board]]|[[Constants ►|Constants]]|
|---|---:|
