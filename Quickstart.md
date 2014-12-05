|[[◄ Installation|Installation]]|[[Board ►|Board]]|
|---|---:|

## Dependencies
To get started with ngGo, you have to include the player service as well as any required player mode services in your application dependencies:

````javascript
angular.module('MyApp', [

    //Main player module
    'ngGo.Player.Service',

    //Player modes you wish to enable
    'ngGo.Player.Mode.Replay.Service',
    'ngGo.Player.Mode.Demo.Service',
    'ngGo.Player.Mode.Solve.Service',
    'ngGo.Player.Mode.Edit.Service'
]);
````

## Configuration
Once the modules are included, you can set any global configuration via the player, board and board theme providers. This step is optional, as the modules are all equipped with sensible default settings.

````javascript
angular.module('MyApp').config(function(
    PlayerProvider, BoardProvider, BoardThemeProvider
) {
        //Player configuration
        PlayerProvider.setConfig({
            arrowKeysNavigation: true,
            scrollWheelNavigation: false
        });

        //Board configuration
        BoardProvider.setConfig({
            coordinates: false
        });

        //Board theme
        BoardThemeProvider.setTheme({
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

For more information about available configuration settings, see [[Board configuration]] and [[Player configuration]].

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

For more information about available configuration attributes, see [[Board configuration]] and [[Player configuration]].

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

|[[◄ Installation|Installation]]|[[Board ►|Board]]|
|---|---:|