|[[◄ Quickstart|Quickstart]]|[[Player ►|Player]]|
|---|---:|

The two main classes you interact with in ngGo are the [[Board]] and [[Player]] classes.

The Board class is used to represent a Go board. It contains various board layers (e.g. grid, stones, markup) and is used for placing and removing objects on these layers as well as drawing or re-drawing them. The class also determines the correct draw size of the board and grid cells, based on the boards grid size, margin and display section.

Board objects are instanced, so you can have as many of them as you'd like. However, please note that since the Player class is a singleton, you can only control one dynamic board at a time.

## Directive
The board has an associated directive which automatically links the board HTML element to a Board instance. To trigger the directive, create a HTML structure in your template with the `board` tag:

````html
<board></board>
````

The board directive will take care of the rest and create a new Board instance linked to this HTML element in its scope under `$scope.Board`.

#### Static vs. dynamic board
The board directive can create both static or dynamic boards. Static boards only draw grid, stones and markup layers and do draw the shadows, score and hover layers. In addition, static boards only create one canvas and all layers draw their content on that canvas.

Use static boards when for example you need to display multiple boards on one page which don't need to be interacted with.

## Interaction
To interact with a Board instance, ...

#### Instantiating manually
If you need more control over the Board instance and want to instantiate it manually in your controller, just include the Board constructor as a dependency and instantiate a new Board on the scope property `$scope.Board`:

````javascript
angular.module('MyApp')
    .controller('MyController', function($scope, Board) {

    //Instantiate a new 9x9 board for the directive
    $scope.Board = new Board(9);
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

## Multiple boards
You can create multiple static boards using for example `ng-repeat`. In your template, make sure you link the Board instances using the `Board` scope identifier:

````html
<div class="board-thumb" ng-repeat="Board in Boards">
    <board static="true"></board>
</div>
````

Then, in your controller, you can instantiate and prepare these instances as needed:

````javascript
angular.module('MyApp')
    .controller('MyController', function($scope, Board, StoneColor) {

    //Prepare board container
    $scope.Boards = [];

    //Create some 5x5 board instances
    var board1 = new Board(5),
        board2 = new Board(5),
        board3 = new Board(5);

    //Add some stones
    board1.add('stones', 1, 1, StoneColor.B);
    board2.add('stones', 2, 2, StoneColor.W);
    board3.add('stones', 3, 3, StoneColor.B);

    //Push to scope
    $scope.Boards.push(board1);
    $scope.Boards.push(board2);
    $scope.Boards.push(board3);
});
````

Of course you can also prepare the stone positions from existing game records and feed them to the board instances all at once.

## Configuration
For details on how to configure a Board instance, please see [[Board configuration]].

## Theme
For details on how to change the theme of a Board instance, please see [[Board theme]].

|[[◄ Quickstart|Quickstart]]|[[Player ►|Player]]|
|---|---:|