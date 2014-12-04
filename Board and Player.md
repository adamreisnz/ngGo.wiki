|[[◄ Quickstart|Quickstart]]|[[Board configuration ►|Board configuration]]|
|---|---:|

The two main classes in ngGo are the Board and Player classes.

The board class is used to represent a Go board. It contains various board layers (e.g. grid, stones, markup) and is used for placing and removing objects on these layers as well as drawing or re-drawing them. The class also determines the correct size of the board and grid cells.

The player class brings a Go board to life and allows a user to interact with it. It handles user input according to the active player mode, it controls objects being added to and removed from the board, it can load game records and it is used to navigate existing game records.

Both of these classes have associated directives which automatically load the player and instantiate board objects.

## Board
To use the board, you need to create some HTML for the board directive to trigger. In your template, create the HTML structure for the board:

````html
<board></board>
````

The board directive will take care of the rest and create a new Board instance in your scope linked to this HTML element. To interact with the board in your application controllers, simply refer to the scope variable _Board_:

````javascript
angular.module('MyApp')
    .controller('MyController', function($scope) {

    //The board instance is available in the scope
    $scope.Board.add('markup', 5, 5, 'triangle');
});
````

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

            //Start auto playing the moves
            Player.play();

            //Interact with the board
            Player.board.toggleCoordinates();
        }
    });
});
````

## Constants
ngGo comes with some predefined constant services to simplify interaction with the library. To use these constants, simply include them as a dependency in your controllers or services.

#### ngGo
This is the main ngGo constant which contains the library name, version, and pre-defined error constants.

#### StoneColor
This constant contains the stone color codes as they are used in ngGo. The constant contains full color names as well as one-letter shortcuts:

````Javascript
angular.module('MyApp')
    .controller('MyController', function($scope, StoneColor) {

    //White stones (-1)
    StoneColor.WHITE;
    StoneColor.W;

    //Black stones (1)
    StoneColor.BLACK;
    StoneColor.B;

    //Empty grid cells (0)
    StoneColor.EMPTY;
    StoneColor.E;

    //Example usage
    $scope.Board.add('stones', 3, 4, StoneColor.W);
    $scope.Board.add('stones', 4, 4, StoneColor.B);
});

````

#### MarkupTypes
This constant contains the markup types in use by ngGo:

````Javascript
angular.module('MyApp')
    .controller('MyController', function($scope, MarkupTypes) {

    //Available markup types
    MarkupTypes.TRIANGLE;
    MarkupTypes.CIRCLE;
    MarkupTypes.SQUARE;
    MarkupTypes.MARK;
    MarkupTypes.SELECT;
    MarkupTypes.LABEL;
    MarkupTypes.LAST;
    MarkupTypes.SAD;
    MarkupTypes.HAPPY;

    //Example usage
    $scope.Board.add('markup', 3, 4, MarkupTypes.TRIANGLE);
    $scope.Board.add('markup', 4, 4, MarkupTypes.CIRCLE);
});

````

#### PlayerModes and PlayerTools
To make it easier to specify player modes and tools, you can make use of these two constants. They contain all the standard modes and tools which are available:

````Javascript
angular.module('MyApp')
    .controller('MyController', function(Player, PlayerModes, PlayerTools) {

    //Player modes
    PlayerModes.REPLAY;
    PlayerModes.DEMO;
    PlayerModes.SOLVE;
    PlayerModes.EDIT;

    //Example usage
    Player.switchMode(PlayerModes.EDIT);
    Player.switchTool(PlayerTools.MARKUP);
});

````

|[[◄ Quickstart|Quickstart]]|[[Board configuration ►|Board configuration]]|
|---|---:|