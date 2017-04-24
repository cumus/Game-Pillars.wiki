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

We'll manage our minimap through an separate class. It has:
* Load function with XML node for value loading
* Update function that detects mouse input and moves the camera when clicked
* Draw function that prints our markers onto the map
* UI_Image pointer for the background
* 2 rectangles we'll use to show our units that contain their altas' section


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


***

## Further Mods

Being a separate class we can modify it to become an **Overworld Map**. Steps:
1. Increasw the image size to fill the screen
2. Set the HUD to onlly call the map draw when needed
3. Exclude enemy unit drawing
4. Exclude camera movement functionality

We can also set it up to be **rhomb shaped**. Steps:
1. Print the relative positions from an isometric point of view
2. Once we detect the mouse is inside the map, we just need to detect the mouse's relative position inside the minimap and move the camera acordingly.
2. Change mouse detection to double triangle detection:

Example:



    float sign (fPoint p1, fPoint p2, fPoint p3)
    {
      return (p1.x - p3.x) * (p2.y - p3.y) - (p2.x - p3.x) * (p1.y - p3.y);
    }

    bool PointInTriangle (fPoint pt, fPoint v1, fPoint v2, fPoint v3)
    {
      bool b1, b2, b3;

      b1 = sign(pt, v1, v2) < 0.0f;
      b2 = sign(pt, v2, v3) < 0.0f;
      b3 = sign(pt, v3, v1) < 0.0f;

      return ((b1 == b2) && (b2 == b3));
    }


The previous example shows a basic detection method, but quite inneficient. Click [here](http://stackoverflow.com/questions/2049582/how-to-determine-if-a-point-is-in-a-2d-triangle) to see different ways to detect if the mouse is inside the map. For an extensive algebra approach click [here](https://books.google.es/books?id=fSZEAAAAQBAJ&pg=PA160&lpg=PA160&dq=c%2B%2B+triangle+point+collision&source=bl&ots=O9s1htN7f4&sig=0885vsXQ3QFYQK0-2vdLtAXvhmo&hl=en&sa=X&ved=0ahUKEwjkt-uWkLzTAhVGVhQKHQvjBPwQ6AEIXzAI#v=onepage&q=c%2B%2B%20triangle%20point%20collision&f=false).



