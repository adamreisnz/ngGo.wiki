|[[◄ Quickstart|Quickstart]]|[[Board configuration ►|Board configuration]]|
|---|---:|

The board class is used to represent a Go board. It contains various board layers (e.g. grid, stones, markup) and is used for placing and removing objects on these layers as well as drawing or re-drawing them. The class also determines the correct size of the board and grid cells.

## Usage
To use the board, you need to create some HTML for the board directive to trigger. In your template, create the HTML structure for the board:

````html
<board></board>
````

The board directive will take care of the rest and create a new Board instance in your scope linked to this HTML element. To interact with the board in your application controllers, simply refer to this scope variable:

````javascript
angular.module('MyApp')
    .controller('MyController', function($scope) {

    //The board instance is available in the scope
    $scope.Board.add('markup', 5, 5, 'triangle');
});
````

|[[◄ Quickstart|Quickstart]]|[[Board configuration ►|Board configuration]]|
|---|---:|