|[[◄ Board configuration|Board configuration]]|[[Player configuration ►|Player configuration]]|
|---|---:|

The board theme is fully customizable using either the BoardThemeProvider (globally) or the board theme instance (per individual board). 

## Theme properties
The following theme properties are available and can be modified. Note that all property values can be specified as a fixed value, or using a function which is evaluated in real-time when drawing. This way, the properties may depend on other properties or for example the grid or board dimensions.

###### General
|Property|Description|
|--------|-----------|
|font|Font for label markup, coordinates, etc.|
|margin|Board margin size as a factor of the available draw width/height.|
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

## Using the BoardThemeProvider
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

## Using the board theme instance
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

## Board background
To set the background of your board, simply use CSS:

````css
player {
    .box-shadow(0 0 15px rgba(60,30,20,0.3));
}
board {
    background: url('assets/images/board.jpg');
}
````

|[[◄ Board configuration|Board configuration]]|[[Player configuration ►|Player configuration]]|
|---|---:|
