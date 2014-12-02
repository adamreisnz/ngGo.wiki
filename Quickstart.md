[[Next (Player API) ►|Player API]]

## Requirements
ngGo requires Angular.js version 1.3.2 or higher.

## Installation
The ngGo library source code files can simply be included in your own project build process if you want to be able to edit or extend the source code.

Alternatively, if you just want to use the library as is, all you need to include is the minified file ngGo.min.js from the build directory. The file ngGo.css contains basic required CSS instructions for the player and board.

## Usage

### Modules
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

### Configuration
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

### HTML
In your application HTML, create the required HTML structure for the Player and Board:

````html
<player mode="edit" tool="markup" last-move-marker="circle">
	<board coordinates="true"></board>
</player>
````

Using specific attributes, you can override some of the global configuration settings per Player/Board instance, for example the starting mode/tool, last move marker, etc.

### Controller
In your controller, include the Player as a dependency and load it up with some game data:

````javascript
angular.module('MyApp').controller('MyController', function($http, Player) {
    $http.get('/path/to/sgf/or/jgf').success(function(data) {
        Player.load(data);
    });
});
````

The Player will accept and auto-detect any supported game record format, e.g. SGF, JGF or a pre-created GameRecord instance. SGF or JGF data is parsed and converted into a GameRecord instance.