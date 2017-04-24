# Minimaps

The first minimap ever was seen in a 1981 video game called _Defender_, a horizontally scrolling shoot 'em up arcade game. It allowed the player to see what was going to be ahead of him before the screen showed the actual scene.

![Defender (1981)](https://qph.ec.quoracdn.net/main-qimg-bea9f0dbb6b54c45586c3df161395a3b)

As games grew bigger, minimaps turned to orientation aids located mainly on corners displaying very few features. They normally include player position, objectives and surrounding terrain; although allied and enemy structures are also very common. An example of a minimap full of features is the _World of Warcraft_ minimap:

![WoW Minimap Legend](http://img8.mmo.mmo4arab.com/wow/10_31/map_improvement/minimaptrackingmenu.jpg)![WoW Minimap](https://vignette2.wikia.nocookie.net/wowwiki/images/7/79/Minimap-4_1_0.png/revision/latest?cb=20110611053708)

* Zoom In & Out
* Mail
* Date
* Time
* Current Location
* Legend (to edit which markers are to be shown)
* Overworld Button
* Dungeon Queue State
* ...

***

## Other Features

### Overworld
An overworld is the opposite of a minimap: a _"bigmap"_. They usually fill the whole screen and show the player a complete map of how all levels are connected. The Legend of Zelda was the first console game to feature an overworld map. Showing a broad area that the player can explore ensures the player that he/she will have many ours of gameplay ahead.

### Layers
Games like the Age of Empires II minimap allow players to communicate through the minimap. They are common in team based multiplayer games showing marks, signals or lines. These features require minimaps to include a layering system for every type of marking.

### Fog of War
Minimaps offer information to the player that further allows him/her to have control over the surroundings. Some games prefer to give the player the chance to explore or just hide this information to place the player at a disadvantaged position. Fog of war also allows the game to not have to load and update assets until discovered by the player; therefore it can be a means for optimization instead of a plain feature for players.

***

## Coding

For a quick minimap programming guide lets make a simple example . In order for it to work we'll need a base atlas for your game's interface grafic resources from which we will load the background and the markers. We'll also need to know where the position of the desired units to be shown. Units shold be idealy in an Entity Manager type class for easy access.

The end result will be a small rectangle at the left-bottom corner showing us the player and the enemy units.

### Header

We'll manage our minimap through an separate class. It will have a UI_Image for the background and 2 marks we'll use to show our units.


    #include "PugiXml\src\pugixml.hpp"
    #include "SDL\include\SDL_rect.h"

    class UI_Image;

    class Minimap
    {
     public:
      Minimap();
      ~Minimap();

      UI_Image* Load(pugi::xml_node& conf);
      void Update();
      void Draw();

     private:
      UI_Image* base;
      SDL_Rect greenMark;
      SDL_Rect redMark;
    };



Being a separate class we can modify it to become an **Overworld Map**. Steps:
* Increasw the image size to fill the screen
* Set the HUD to onlly call the map draw when needed
* Exclude enemy unit drawing
* Exclude camera movement functionality



XML file for easy-to-change values



