|[[◄ Board configuration|Board configuration]]|[[Player configuration ►|Player configuration]]|
|---|---:|

The board theme is fully customizable using either the BoardThemeProvider (globally) or the board theme instance (per individual board). 

## Theme properties
The following theme properties are available and can be modified. Note that all property values can be specified as a fixed value, or using a function which is evaluated in real-time when drawing. This way, the properties may depend on other properties or for example the grid or board dimensions.

#### Board
|Property|Description|
|--------|-----------|
|margin|Board margin size as a factor of the cell size.|

#### Stones
|Property|Description|
|--------|-----------|
|style|The draw handler to use for stones. Choose one of the existing (shell, glass, mono) or specify a custom handler service.|
|shadow|Whether or not to draw stone shadows on the board.|
|radius|The stone radius, defaults to half the grid cell size.|
|mono|Sub configuration for mono colored stones|
|mini|Sub configuration for the small stones used during scoring.|
|faded|Sub configuration for the stones used to indicate prisoners or as a hover mouse pointer.|

#### Shadows
|Property|Description|
|--------|-----------|
|color|The shadow color.|
|size|The shadow size.|
|blur|The shadow blur size.|
|offsetX|Offset in X direction.|
|offsetY|Offset in Y direction.|

#### Markup
|Property|Description|
|--------|-----------|
|color|Standard markup color.|
|lineWidth|Line width to use when drawing markup.|
|triangle|Sub configuration for the triangle markup type.|
|square|Sub configuration for the square markup type.|
|circle|Sub configuration for the circle markup type.|
|mark|Sub configuration for the mark markup type.|
|last|Sub configuration for the last move markup type.|
|smiley|Sub configuration for smiley markup types.|
|label|Sub configuration for the label markup type.|
|variation|Sub configuration for variation indicators.|
|solution|Sub configuration for solution path indicators.|

#### Grid & star points
|Property|Description|
|--------|-----------|
|lineColor|Grid lines color.|
|lineWidth|Grid lines width.|
|star|Star points subconfiguration.|
|star.points|The star point locations for a given board size.|
|star.color|Star points color.|
|star.radius|Star points radius.|

#### Coordinates
|Property|Description|
|--------|-----------|
|color|Coordinates color.|
|margin|Board margin to use when showing coordinates, factor of cell size.|
|vertical|Sub configuration for the vertical coordinates axis.|
|horizontal|Sub configuration for the horizontal coordinates axis.|
|_axis_.font|Font to use for the coordinate axis.|
|_axis_.style|Style for the coordinate axis (e.g. numbers, kanji, letters, zerobased, sgf) or a custom generator function).|
|_axis_.inverse|Inverse the coordinates along this axis.|
|_axis_.size|Size determination function for this axis.|

## Using the BoardThemeProvider
Using the BoardThemeProvider, any of the available board theme aspects can be configured as follows:

````javascript
angular.module('MyApp').config(function(
    BoardThemeProvider
) {
        //Board theme
        BoardThemeProvider.setConfig({
            markup: {
                variation: {
                    color: 'rgba(86,114,30,0.9)',
                }
            },
            stone {
                style: 'shell',
            },
            coordinates: {
                vertical: {
                    style: 'kanji',
                    inverse: false
                },
                horizontal: {
                    style: 'numbers',
                    inverse: false
                }
            }
        });
    });
});
````

## Using the board theme instance
Each board instance is automatically assigned a board theme instance which can be used to manipulate the board theme for that board in real-time:

````javascript
angular.module('MyApp')
    .controller('MyController', function($scope, StoneColor) {

    //The board theme instance is attached to the board instance
    //and is accessible via the Board.theme attribute
    $scope.Board.theme.reset();

    //Properties in the theme can be set using the dot notation
    $scope.Board.theme.set('stone.style', 'mono');
    $scope.Board.theme.set('coordinates.vertical.style', 'kanji');

    //To get values, also use the dot notation. You can supply arguments
    //for the theme generator functions if needed.
    var markupColorW = $scope.Board.theme.get('markup.color', StoneColor.W),
        markupColorB = $scope.Board.theme.get('markup.color', StoneColor.B);
});
````

You can also create your own pre-defined board theme instance real-time and feed it to a board instance:

````javascript
angular.module('MyApp')
    .controller('MyController', function($scope, BoardTheme, StoneColor) {

    //Create our own board theme
    var themeRedGreenStones = new BoardTheme({
        stone: {
            style: 'mono',
            mono: {
                color: function(stoneColor) {
                    if (stoneColor == StoneColor.W) {
                        return '#0f0';
                    }
                    return '#f00';
                }
            }
        }
    });

    //Feed it to the board
    $scope.Board.setTheme(themeRedGreenStones);
});
````

## Board background
To set the background of your board, simply use CSS. A sample board background image is included with the library.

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