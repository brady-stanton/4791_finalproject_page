# 4791_finalproject_page
Webpage for deliverables for my final project for CPSC 4791.

## Beta Deliverable
[Beta Deliverable Video](https://www.youtube.com/watch?v=Dv6ZKE9Uzyo)

## Engine Diagram

I drew out the engine diagram below. Some things are a bit jumbled, but it roughly covers everything.

![architecture](./architecture.jpeg)

## Engine Documentation

The engine's API documentation provides information about its modules, classes, components, functions, and properties.

[Full engine documentation](docs/index.html)

## Demo Video

A recorded 3-minute demonstration of my engine as well as the small game I built with it is linked below. The video does show many features of the engine, but not everything. It also does not highlight exactly how everything is implemented - the implementation details can be found of course in the full code, as well as the documentation.

[Game Engine Demo](https://youtu.be/VELw9kqqt8I)

## Game Build

The game I created with my engine has its full build in "ChromaticGame". From this directory, simply running the executable with ./prog_game should launch the game, which has 4 distinct levels.

Or, you can download a ZIP of this file here:
[Download](ChromaticGame.zip)

I have also added the entire Engine folder from my final project as a ZIP to this repo for demonstration purposes. That can be downloaded below:
[Download](Engine.zip)

## Post Mortem

I added many of the design patterns that we discussed over the course of this class to my engine. These have made it quite robust and able to handle additions of new features fairly easily, but I ended up spending the vast majority of my time on this rather than using the systems in very cool ways. I would have liked to spend more time designing a better game using my engine.

I am very happy with how the engine allows easily adding new objects and components to those objects in a given level. I think that it is very simple to use and does not require too much instruction. I also like that the status gives information about what is wrong if something is. I think that the ease of recoloring existing tilemaps especially was very nice, because it lets a designer quickly add different colors to different levels with the same original file. I am also happy with the save system and all of the serializing and deserializing that came with it, but there is certainly room for improvement there (save current motion, only save at certain points, etc).

If given another month (and I plan to keep building this over the next few), I would add more scripts to the game to allow for more interesting behavior. For example, while designing I was thinking of adding some type of dash for the player, or moving platforms, or collision that works properly with every type of transformation rather than just AABBs. The way levels are connected could also definitely use work, and I think some way to open multiple levels at once in the editor would be better. I think they could also be connected with some external menu like a world screen as in NSMBWii rather than just connected level after level. I also think that the ability to add behaviors to tiles, making them similar to game objects, would be interesting, but would probably require a pretty large rewrite. 

