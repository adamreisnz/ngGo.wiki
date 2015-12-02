|[[◄ Board theme|Board theme]]|[[Player events ►|Player events]]|
|---|---:|

The player can be configured in three ways: via the PlayerProvider during the application configuration phase, via attributes on the HTML element or in real-time via the player API. 

Attributes on the HTML element will override any settings provided via the PlayerProvider, while settings passed to the PlayerProvider will override any default player settings. Not all settings can be configured via attributes.

## Settings
The following player settings are available.

#### General

|Setting|Default|Description|
|---------|-----|-----------|
|mode|replay|Sets the initial player mode to the specified mode.|
|tool|move|Sets the initial player tool to activate.|
|arrowKeysNavigation|true|Enable or disable arrow keys navigation.|
|scrollWheelNavigation|true|Enable or disable scroll wheel navigation.|
|lastMoveMarker|last|The markup type to use for marking the last move, or empty for none.|
|variationMarkup|true|Show or hide variation markup on the board.|
|variationChildren|true|Show variations of successor nodes.|
|variationSiblings|false|Show variations to current node.|

#### Replay mode

|Setting|Default|Description|
|---------|-----|-----------|
|autoPlayDelay|1000|Delay in ms between auto-play moves.|

#### Solve mode

|Setting|Default|Description|
|---------|-----|-----------|
|solutionPaths|false|Show or hide solution paths on the board when in solve mode.|
|playerColor|1|Set the player color.|
|solveAutoPlay|true|Use auto-play in solve mode for opponent moves.|
|solveAutoPlayDelay|500|Delay in ms between solve mode auto-play moves.|

## Using the PlayerProvider
Using the PlayerProvider, any of the available player settings can be configured as follows:

````javascript
angular.module('MyApp').config(function(PlayerProvider) {
  
  //Player configuration
  PlayerProvider.setConfig({
    solutionPaths: true,
    scrollWheelNavigation: false
  });
});
````

You can provide settings for any of the player modes using just the PlayerProvider. If you need to explicitly change the default settings of the individual player modes, you can use their respective providers.

## Using attributes
Using attributes, some of the player settings can be configured as follows:

````html
<player mode="replay" tool="move" variation-markup="true">
  <board coordinates="true"></board>
</player>
````

Since attributes can't contain booleans, all boolean value settings can be specified in the attributes as truthy or falsey strings ("true" / "false") or numbers (1 / 0).

The following settings can currently be set using attributes:

|Setting|Attribute|
|-------|---------|
|mode|mode|
|tool|tool|
|lastMoveMarker|last-move-marker|
|variationMarkup|variation-markup|
|solutionPaths|solution-paths|

## Using the player API
Some configuration settings can be controlled in real-time using the player API:

````javascript
//Switch player mode
Player.switchMode('solve');

//Switch player tool
Player.switchTool('score');

//Set arrow keys navigation
Player.setArrowKeysNavigation(true);

//Set scroll wheel navigation
Player.setScrollWheelNavigation(false);

//Set the last move marker
Player.setLastMoveMarker('triangle');

//Set variation marking
Player.setVariationMarkup(false, true, false);

//Toggle or explicitly set solution path displaying
Player.toggleSolutionPaths();
Player.toggleSolutionPaths(true);
````

|[[◄ Board theme|Board theme]]|[[Player events ►|Player events]]|
|---|---:|