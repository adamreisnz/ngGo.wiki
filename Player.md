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

The player directive will take care of the rest and link the player to the encapsulated board.

## Interaction
To interact with the player in your application controllers, simply load the Player class as a dependency. To interact with the board the player is wrapped around, you can use _Player.board_:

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
If you apply controllers directly onto HTML elements which contain the player and board HTML, the board instance may not be ready yet when your application controller fires. This is due to the order Angular loads controllers and directives.

This problem can be circumvented in two ways however. You can either use state controllers (e.g. ui-router) with partial templates, as with those, the directives are loaded before the state controller fires, so your board instance will be ready. Alternatively, you can listen for the "boardReady" event, which the player fires as soon as a board instance has been set:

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

|[[◄ Board|Board]]|[[Constants ►|Constants]]|
|---|---:|
