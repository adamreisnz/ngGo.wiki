|[[◄ Quickstart|Quickstart]]|[[Board ►|Board]]|
|---|---:|

The player brings a Go board to life and allows a user to interact with it. It handles user input according to the active player mode, it controls objects being added to and removed from the board, it can load game records and it is used to navigate existing game records.

Unless you want to display a static board position, this is the class you'd use by default.

## HTML
To use the player, you need to create some HTML for the player directive to trigger. In your template, create the desired HTML structure for the board, and then encase it with the player tag:

````html
<player>
    <board coordinates="true"></board>
</player>
````

## Configuration
The player can be configured in two ways: via attributes on the element, or via the PlayerProvider during the application configuration phase. Attributes on the element will override any settings provided via the PlayerProvider, while settings passed to the PlayerProvider will override any default player settings.

#### Using attributes
Using specific attributes, you can control some of the settings of the player:

````html
<player mode="edit" tool="markup" last-move-marker="circle">
	<board coordinates="true"></board>
</player>
````

The following attributes can be set.

###### mode
_string_, replay | edit | solve
Sets the initial player mode to the specified mode.

###### tool
_string_, none | move | score | setup | markup
Sets the initial player tool to activate.

###### variation-markup
_bool_, true | false | 1 | 0
Show or hide variation markup on the board.

###### solution-paths
_bool_, true | false | 1 | 0
Show or hide solution paths on the board when in solve mode.

###### arrow-keys-navigation
_bool_, true | false | 1 | 0
Enable or disable arrow keys navigation.

###### scroll-wheel-navigation
_bool_, true | false | 1 | 0
Enable or disable scroll wheel navigation.

###### mark-last-move
_bool_, true | false | 1 | 0
Choose whether to mark the last move on the board.

###### last-move-marker
_string_, triangle | circle | square | mark | select | last | happy | sad
The markup type to use for marking the last move. Can be any valid markup type, but the values specified above are supported by default.

#### Using the PlayerProvider
Using the PlayerProvider, the player can be configured as follows:

````javascript
angular.module('MyApp').config(function(
    PlayerProvider
) {
        //Player configuration
        PlayerProvider.setConfig({
            arrowKeysNavigation: true,
            scrollWheelNavigation: false
        });
    });
});
````
|[[◄ Quickstart|Quickstart]]|[[Board ►|Board]]|
|---|---:|