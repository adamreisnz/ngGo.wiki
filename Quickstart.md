|[[◄ Installation|Installation]]|[[Player ►|Player]]|
|---|---:|

## Dependencies
To get started with the ngGo Player, you have to include the main Player module as well as any required Player Modes in your application dependencies:

````javascript
angular.module('MyApp', [

    //Main player module
    'ngGo.Player.Service',

    //Available player modes
    'ngGo.Player.Mode.Replay.Service',
    'ngGo.Player.Mode.Edit.Service',
    'ngGo.Player.Mode.Solve.Service'
]);
````

## Configuration
Once the modules are included, you can set any global configuration via the Player, Board and BoardTheme providers. This step is optional, as the modules are all provided with sensible default settings.

````javascript
angular.module('MyApp').config(function(
    PlayerProvider, BoardProvider, BoardThemeProvider
) {
        //Default player configuration
        PlayerProvider.setConfig({
            arrowKeysNavigation: true,
            scrollWheelNavigation: false
        });

        //Default board configuration
        BoardProvider.setConfig({
            defaultSize: 19,
            coordinates: false
        });

        //Default board theme
        BoardThemeProvider.setTheme({
            markupVariationColor: 'rgba(86,114,30,0.9)',
            stoneStyle: 'shell',
            stoneShadow: false
        });
    });
});
````

## HTML
In your application HTML, create the required HTML structure for the Player and Board. The minimum required HTML is the following:

````html
<player>
    <board></board>
</player>
````

However, using specific attributes, you can override some of the global configuration settings of the player and board, for example:

````html
<player mode="edit" tool="markup" last-move-marker="circle">
	<board coordinates="true"></board>
</player>
````

## Controller
In your controller, include the Player as a dependency and load it up with some game data:

````javascript
angular.module('MyApp')
    .controller('MyController', function($http, Player) {

    //Get game record data from a remote source
    $http.get('/path/to/sgf/or/jgf').success(function(data) {
        Player.load(data);
    });
});
````

The Player will accept and auto-detect any supported game record format, e.g. SGF, JGF or a pre-created GameRecord instance. SGF or JGF data is parsed and converted into a GameRecord instance.

|[[◄ Installation|Installation]]|[[Player ►|Player]]|
|---|---:|