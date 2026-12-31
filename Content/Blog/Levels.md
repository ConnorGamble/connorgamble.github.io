---
title: Level loading systems
lead: One room after another, after another...
published: 2026-12-10
cover: media/GamePortfolio/BoomerShooter/ArenaScreenshot.png

tags: [ UBS, Godot, C#, .Net ]
---
The player would inevitably get bored running around the same levels and dungeons consistently. 

To combat this, I spent some time designing a level generator which would allow the game to transition from one level to another, seamlessly.

The way I've done this, is when the player hits an end game trigger (currently just a donut so I can see where it is). The screen will fade to black, load the level and then fade back in so it looks smooth.

I've intentionally designed the `LevelManager` in a way which allows for the abstraction of core functionality. For instance, the method to load scenes is isolated in its own function so any changes which might be needed for performance happen in one place only, as good code should.

Given the very simple nature of the arenas which I've designed to prove out and test the concept, they are very quick to load, which might also just be Godot's performance under the hood as a whole. 

I expect the logic to become a bit more complex and there will eventually be other systems which will keep track of how many of each rooms you've been too as well as what kind of rooms. The intention here is to give the player ample opportunity to visit the other, non-combat areas, think like stores, health recovery rooms etc.

As you'd imagine, there's nothing really flashy here to show off either. (unless you would consider a fade in/out or some dummy levels flashy)

The next one will have some more to stare at though as it'll be on shaders and how I'm trying to make the scenes feel a little closer to what I'm aiming for.