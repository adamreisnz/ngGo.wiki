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
|margin|0.04|Board margin size as a factor of the available draw width/height.|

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
The board theme is fully customizable using either the BoardThemeProvider (globally) or the board theme instance (per individual board). 

#### Available theme properties
The following theme properties are available and can be modified. Note that all property values can be specified as a fixed value, or using a function which is evaluated in real-time when drawing. This way, the properties may depend on other properties or for example the grid or board dimensions.

###### General
|Property|Description|
|--------|-----------|
|font|Font for label markup, coordinates, etc.|
|canvasTranslate|Canvas translation factor to prevent blurryness. Should not need any changes.|

###### Stones
|Property|Description|
|--------|-----------|
|stoneStyle|The draw handler to use for stones. Choose one of the existing (shell, glass, mono) or specify a custom handler service.|
|stoneShadow|Whether or not to draw stone shadows on the board.|
|stoneMiniScale|The scale of mini stones (small stones used during scoring).|
|stoneFadedAlpha|The alpha of faded stones (used to indicate prisoners or as hover mouse pointer).|
|stoneColorMonoBlack|The color for black mono-colored stones.|
|stoneColorMonoWhite|The color for white mono-colored stones.|
|stoneRadius|The stone radius, defaults to half the grid cell size.|

###### Shadows
|Property|Description|
|--------|-----------|
|shadowColor|Shadow color.|
|shadowTransparentColor|The transparent color for shadow generation.|
|shadowSize|The shadow size.|
|shadowBlur|The shadow blur size.|

###### Markup
|Property|Description|
|--------|-----------|
|markupColor|Standard markup color.|
|markupVariationColor|Markup color to indicate variations.|
|markupTriangleScale|Scale of triangle markup.|
|markupSquareScale|Scale of square markup.|
|markupCircleScale|Scale of circle markup.|
|markupMarkScale|Scale of mark markup.|
|markupSmileyScale|Scale of similey markup.|
|markupLastScale|Scale of smiley markup.|
|markupLineCap|Line cap to use for drawing lines and paths.|
|markupLineWidth|Line width to use when drawing markup.|

###### Problem paths
|Property|Description|
|--------|-----------|
|problemSolutionMarkup|Markup type to indicate correct solution paths with.|
|problemSolutionColor|Color for the correct solution path markup.|
|problemSolutionScale|Scale for the correct solution path markup.|
|problemInvalidMarkup|Markup type to indicate invalid solution paths with.|
|problemInvalidColor|Color for the invalid solution path markup.|
|problemInvalidScale|Scale for the invalid solution path markup.|

###### Grid & star points
|Property|Description|
|--------|-----------|
|gridLineColor|Color for gridlines.|
|gridLineWidth|Grid lines width.|
|starPoints|Star point coordinates per board size.|
|starColor|Star points color.|
|starRadius|Radius of star points.|

###### Coordinates
|Property|Description|
|--------|-----------|
|coordinatesVertical|Coordinates to use for the vertical axis (e.g. numbers, kanji, letters) or a custom generator function.|
|coordinatesHorizontal|Coordinates to use for the horizontal axis (e.g. numbers, kanji, letters) or a custom generator function.|
|coordinatesVerticalInverse|Whether to inverse the vertical coordinates|
|coordinatesHorizontalInverse|Whether to inverse the horizontal coordinates|
|coordinatesMargin|Board margin to use when showing coordinates.|
|coordinatesColor|Color for coordinates.|
|coordinatesSize|Size for coordinates.|

#### Using the BoardThemeProvider
Using the BoardThemeProvider, any of the available board theme aspects can be configured as follows:

````javascript
angular.module('MyApp').config(function(
    BoardThemeProvider
) {
        //Board theme
        BoardThemeProvider.setConfig({
            markupVariationColor: 'rgba(86,114,30,0.9)',
            stoneStyle: 'shell',
            stoneShadow: true
        });
    });
});
````

#### Using the board theme instance
Each board instance is automatically assigned a board theme instance which can be used to manipulate the board theme for that board in real-time:

````javascript
angular.module('MyApp')
    .controller('MyController', function($scope) {

    //The board theme instance is attached to the board instance
    //and is accessible via the Board.theme attribute, or using the
    //Board.getTheme() method
    $scope.Board.theme.set('stoneStyle', 'mono');
    $scope.Board.theme.reset();
});
````

You can also create your own pre-defined board theme instance real-time and feed it to a board instance:

````javascript
angular.module('MyApp')
    .controller('MyController', function($scope, BoardTheme) {

    //Create our own board theme
    var myTheme = new BoardTheme({
        stoneStyle: 'mono',
        stoneColorMonoBlack: '#f00',
        stoneColorMonoWhite: '#0f0'
    });

    //Feed it to the board
    $scope.Board.setTheme(myTheme);
});
````

#### Board background
To set the background of your board, simply use CSS:

````css
player {
    .box-shadow(0 0 15px rgba(60,30,20,0.3));
}
board {
    background: url('assets/images/board.jpg');
}
````

|[[◄ Quickstart|Quickstart]]|[[Player ►|Player]]|
|---|---:|