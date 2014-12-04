|[[◄ Board and Player|Board and Player]]|[[Board configuration ►|Board configuration]]|
|---|---:|

ngGo comes with some predefined constant services to simplify interaction with the library. To use these constants, simply include them as a dependency in your controllers or services.

## ngGo
This is the main ngGo constant which contains the library name, version, and pre-defined error constants:

````Javascript
angular.module('MyApp')
    .controller('MyController', function(ngGo) {

    //General information
    ngGo.name;
    ngGo.version;

    //Error codes
    ngGo.error.MOVE_OUT_OF_BOUNDS;
    ngGo.error.MOVE_ALREADY_HAS_STONE;
    ngGo.error.MOVE_IS_SUICIDE;
    ngGo.error.MOVE_IS_REPEATING;
});

````

## StoneColor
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

## MarkupTypes
This constant contains the markup types in use by ngGo:

````Javascript
angular.module('MyApp')
    .controller('MyController', function($scope, MarkupTypes) {

    //Markup types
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

## PlayerModes and PlayerTools
To make it easier to specify player modes and tools, you can make use of these two constants. They contain all the standard modes and tools which are available:

````Javascript
angular.module('MyApp')
    .controller('MyController', function(Player, PlayerModes, PlayerTools) {

    //Player modes
    PlayerModes.REPLAY;
    PlayerModes.DEMO;
    PlayerModes.SOLVE;
    PlayerModes.EDIT;

    //Player tools
    PlayerTools.NONE;
    PlayerTools.MOVE;
    PlayerTools.SCORE;
    PlayerTools.SETUP;
    PlayerTools.MARKUP;

    //Example usage
    Player.switchMode(PlayerModes.EDIT);
    Player.switchTool(PlayerTools.MARKUP);
});

````

|[[◄ Board and Player|Board and Player]]|[[Board configuration ►|Board configuration]]|
|---|---:|