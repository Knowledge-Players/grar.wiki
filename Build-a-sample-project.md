Here's some tips and samples to start with GRAR.  

# Create an application with XML files
## Init the game with an XML file
GRAR can use its XML parser to create the structure of your application. Its game object can be initialized by giving it an XML file.  

    game.init(Xml.parse(Assets.getText("MyStructure.xml")));
A sample structure XML can be found in the `samples` folder of the repository.
## What about parts?
Each time GRAR will find a part in your structure, it will load the matching XML file (indicated by the `Content` attribute) and initialized the part with the informations in it. It will be the same for the activities you want to create.
## Is that the same for the display?
Yes! If you gave GRAR a display file in the `Display` attribute, it will parsed it and apply it to your part.

# Create an application with code
If you want to use the code to create the structure, GRAR is here for you too! Don't forget to check the [API documentation](http://knowledge-players.github.com/grar/).  
First you'll need a game:  

    var game = new Game();
Then you can add parts:  

    game.addPart(0, new Part());
> Tips: You can recover all the part in a game by using `game.getAllParts()`  

If you want to modify the activities in a game, just play with the `activities` array:

    game.activities.add(new Activity());

# Control your game from the beginning to the end
When your game is fully loaded and ready to begin, it will dispatch a `PartEvent.PART_LOADED`. Just add a listener for that event and you will be able to start your application.

When you reach the end of your game, it will dispatch a `GameEvent.GAME_OVER`. Like the start, listen to that event and you will end your application with class!