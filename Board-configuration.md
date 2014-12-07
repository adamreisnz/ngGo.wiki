|[[◄ Constants|Constants]]|[[Board theme ►|Board theme]]|
|---|---:|

The board can be configured in three ways: via the BoardProvider during the application configuration phase, via attributes on the HTML element or in real-time via the board API. 

Attributes on the HTML element will override any settings provided via the BoardProvider, while settings passed to the BoardProvider will override any default board settings. Not all settings can be configured via attributes.

## Settings
The following board settings are available:

|Setting|Default|Description|
|-------|-------|-----------|
|coordinates|false|Whether to display board grid coordinates.|
|width|0|Initial board width|
|height|0|Initial board height|
|section|{top:0,right:0,bottom:0,left:0}|Limits the display of the board to a particular section, by specifying how many rows or columns are to be hidden from each side.|
|cutoff|[]|Grid cut-off on certain sides, e.g. ["top", "left"]. This setting does not actually change the size of the board that is being displayed. Instead, it only changes the way grid lines at the specified board sides are displayed, making them appear cut-off, as if the board is larger than what's being displayed.|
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
Board.resetMargin();

//Set the grid cutoff
Board.setCutoff(["top", "left"]);

//Set the board section
Board.setSection({
    top: 5,
    left: 5,
    bottom: 0,
    right: 0
});
````

|[[◄ Constants|Constants]]|[[Board theme ►|Board theme]]|
|---|---:|
