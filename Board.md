|[[◄ Quickstart|Quickstart]]|[[Player ►|Player]]|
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

## Configuration
The board can be configured in three ways: via the BoardProvider during the application configuration phase, via attributes on the HTML element or in real-time via the board API. 

Attributes on the HTML element will override any settings provided via the BoardProvider, while settings passed to the BoardProvider will override any default board settings. Not all settings can be configured via attributes.

#### Available settings
The following board settings are available:

|Setting|Default|Description|
|-------|-------|-----------|
|defaultSize|0|The default board grid size. Can be specified as a single integer (for square boards) or with explicit width/height, e.g. 9x9. Note that the default size is left at 0 intentionally, to prevent needless re-draws when loading SGF/JGF data.|
|coordinates|false|Choose whether to display board grid coordinates.|
|section|{top:0,right:0,bottom:0,left:0}|Section of the board to cut off.|

#### Using the BoardProvider
Using the BoardProvider, any of the available board settings can be configured as follows:

````javascript
angular.module('MyApp').config(function(
    BoardProvider
) {
        //Board configuration
        BoardProvider.setConfig({
            defaultSize: '9x9',
            coordinates: true,
            section: {
                top: 5,
                left: 2
            }
        });
    });
});
````

#### Using attributes
Using attributes, some of the board settings can be configured as follows:

````html
<board coordinates="true" size="9x9"></board>
````

Since attributes can't contain booleans, all boolean value settings can be specified in the attributes as truthy or falsey strings ("true" / "false") or numbers (1 / 0).

The following settings can currently be set using attributes:

|Setting|Attribute|
|-------|---------|
|coordinates|coordinates|
|defaultSize|size|

#### Using the board API
Some of the board configuration options are exposed via the board API:

````javascript
//Set the board size
Board.setSize(w, h);

//Set the board section
Board.setSection({
    top: 0,
    left: 5,
    bottom: 0,
    right: 0
});

//Set or reset the board margin
Board.setMargin(0.1);
Board.resetMargin();

//Toggle board coordinates
Board.toggleCoordinates();

//Explicitly turn board coordinates on or off
Board.toggleCoordinates(true);
Board.toggleCoordinates(false);
````

## Theme
For details about how to adjust the board theme, please see the [[Theme]] page.

|[[◄ Quickstart|Quickstart]]|[[Player ►|Player]]|
|---|---:|