|[[◄ Player events|Player events]]|
|---|

The player can be controlled with several simple commands.

## Auto play
The player can auto play through the moves in a game record and be stopped at any time again:

````javascript
//Start auto playing with a 2 second delay between moves
Player.start(2000);

//Stop the auto play
Player.stop();
````

## Game record navigation
To manually navigate the game record, use one of the following:

````javascript
//Go to the next position
Player.next();

//Go to the next position, specify variation
Player.next(2);

//Go to the previous position
Player.previous();

//Go to the last position
Player.last();

//Go to the first position
Player.first();

//Go to a specific move number
Player.goto(25);

//Go to a specific named node
Player.goto('tutorial-start');

//Go to a specific path (GamePath instance)
Player.goto(path);
````

|[[◄ Player events|Player events]]|
|---|