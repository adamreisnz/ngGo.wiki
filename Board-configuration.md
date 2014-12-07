|[[◄ Constants|Constants]]|[[Board theme ►|Board theme]]|
|---|---:|

The board can be configured in a multitude of ways: via the BoardProvider during the application configuration phase, when instantiating a Board instance, via attributes on the HTML element, in real-time via the board API, or via instructions in the game record file (JGF). Each of these methods are discussed here in detail.

## Available settings
The following board settings are available:

|Setting|Default|Description|
|-------|-------|-----------|
|width|0|Initial board width|
|height|0|Initial board height|
|section|{top:0,right:0,bottom:0,left:0}|Limits the display of the board to a particular section, by specifying how many rows or columns are to be hidden from each side.|
|cutoff|[]|Grid cut-off on certain sides, e.g. ["top", "left"]. This setting does not actually change the size of the board that is being displayed. Instead, it only changes the way grid lines at the specified board sides are displayed, making them appear cut-off, as if the board is larger than what's being displayed.|
|coordinates|false|Whether to display board grid coordinates.|
|colorMultiplier|1|Used to switch board colors, set to -1 to flip colors.|

## Using the BoardProvider
Using the BoardProvider, any of the available board settings can be configured as follows:

````javascript
angular.module('MyApp').config(function(
    BoardProvider
) {
        //Board configuration
        BoardProvider.setConfig({
            coordinates: true,
            cutoff: ["right", "bottom"]
        });
    });
});
````

Settings passed through the BoardProvider will become the default board settings for all boards.

## Using instances
When instancing a new Board object, a configuration object can be passed to the instance to process:

````javascript
var myBoard = new Board({width: 9, height: 9, coordinates: true});
````

Settings passed when instancing will override the default board settings.

## Using attributes
Using attributes, some of the board settings can be configured as follows:

````html
<board coordinates="true" size="9x9" cutoff="top,left"></board>
````

Since attributes can't contain booleans, all boolean value settings can be specified in the attributes as truthy or falsey strings ("true" / "false") or numbers (1 / 0).

The following settings can currently be set using attributes:

|Setting|Attribute|
|-------|---------|
|coordinates|coordinates|
|width, height|size|
|cutoff|cutoff|
|colorMultiplier|color-multiplier|

Settings set via attributes will override default settings, as well as any settings passed when instancing the board.

**Note:** the attributes are being watched by the board directive, so when they change, the corresponding board setting will be triggered to update as well.

## Using the board API
Some of the board configuration options are exposed via the board API:

````javascript
//Toggle board coordinates
Board.toggleCoordinates();

//Explicitly turn board coordinates on or off
Board.toggleCoordinates(true);
Board.toggleCoordinates(false);

//Set the board size
Board.setSize(w, h);

//Set or reset the board margin
Board.setMargin(0.1);
Board.setMargin();

//Set or remove the grid cutoff
Board.setCutoff(["top", "left"]);
Board.setCutoff();

//Set the board section
Board.setSection({
    top: 5,
    left: 5,
    bottom: 0,
    right: 0
});

//Swap the colors or explicitly specify a multiplier
Board.swapColors();
Board.swapColors(-1);
````

## Using the game record
Board settings can also be specified in a game record, which, if loaded by the Player, will be passed to the board instance for processing. All of the available board settings can be set in this way, but they use underscore notation instead of camel case:

````javascript
//Sample JGF data
var jgf = {
    "record": {
        "application": "ngGo v3.0.4",
        "version": 1,
        "charset": "UTF-8"
    },
    "game": {
        "type": "go",
    },

    //These are the board settings which will be processed
    //by the player when the game data is loaded.
    "board": {
        "width": 8,
        "height": 6,
        "cutoff": ["right", "bottom"],
        "coordinates": true,
        "color_multiplier": -1
    },
    "tree": []
};

//Load data
Player.load(jgf);
````

Since these settings are processed in real-time, they will overwrite any default settings, settings passed when instancing the Board, or even HTML attribute settings.

|[[◄ Constants|Constants]]|[[Board theme ►|Board theme]]|
|---|---:|
