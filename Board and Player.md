|[[◄ Quickstart|Quickstart]]|[[Constants ►|Constants]]|
|---|---:|

The two main classes you interacat with in ngGo are the Board and Player classes.

The board class is used to represent a Go board. It contains various board layers (e.g. grid, stones, markup) and is used for placing and removing objects on these layers as well as drawing or re-drawing them. The class also determines the correct size of the board and grid cells.

The player class brings a Go board to life and allows a user to interact with it. It handles user input according to the active player mode, it controls objects being added to and removed from the board, it can load game records and it is used to navigate existing game records.

Both of these classes have associated directives which automatically load the player and instantiate board objects. 

Please note that the Player class is a singleton, and you can only have one player active at a time. Board objects are instanced, and you can have as many of them on the page as you'd like.

## Board
To use the board, you need to create some HTML for the board directive to trigger. In your template, create the HTML structure for the board:

````html
<board></board>
````

The board directive will take care of the rest and create a new Board instance linked to this HTML element in its scope under `$scope.Board`.

#### Instantiating manually
If you need more control over the Board instance and want to instantiate it manually in your controller, just include the Board constructor as a dependency and instantiate a new Board on the scope property `$scope.Board`:

````javascript
angular.module('MyApp')
    .controller('MyController', function($scope, Board) {

    //Instantiate a new board for the directive
    $scope.Board = new Board();
    $scope.Board.add('markup', 5, 5, 'triangle');
});
````

It is assumed this controller is in the parent scope of the board, e.g. a HTML structure as follows:

````html
<div class="some-wrapper" ng-controller="MyController">
    <board></board>
</div>
````

Since the controller is executed before the board directive, the board directive will find the Board instance in the scope and use it. Be careful if you do this when you have multiple boards within the same scope, as they will all share the same Board instance.

## Player
To wrap the player around a board, you need to create some HTML for the player directive to trigger. In your template, create the desired HTML structure for the board, and then encase it with the player tag:

````html
<player>
    <board coordinates="true"></board>
</player>
````

The player directive will take care of the rest and link the player to the encapsulated board.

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

|[[◄ Quickstart|Quickstart]]|[[Constants ►|Constants]]|
|---|---:|