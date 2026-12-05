---
title: Interactions
lead: Kick that thing!
published: 2026-11-01
cover: media/GamePortfolio/BoomerShooter/Barrel.png

tags: [ UBS, Godot, C#, .Net ]
---

# It's not static anymore!
Now that some things can actually move due to player interactions, it feels like a natural next step to start working on the interaction framework.

Get your shoes on, it's time to give things a boot. Specifically, the barrels. 

I've created an `Interactable` interface, which I can use to expand upon the interactables within the game. 

The barrel was the first thing which I implemented. Giving it a good kick. It took a bit of tinkering, since I had to make sure that the impact was coming from where the player was looking at the barrel. 

For example if you're looking at the top of the barrel, you'd probably expect it to tip. But if you were looking from the bottom then you might expect it to launch into the air.

On top of that, I made sure that they also react to any projectiles which are fired at them. Since if you fire a full shotgun spread into a barrel, surely it would move? It also opens up for target practice...

# Can it be applied to anything else? 
Well for the start of the actual game, I've imagined beginning each run by kicking a door off the hinges which allows you to progress out and continue the run.

Naturally, this fit well into the barrel being kicked so just lob the script on and job done. 

I didn't actually start with this idea, initially I was thinking of something which was like a sliding door. Kind of like a prison door.

Obviously the player needed to know that they could interact with it though so I worked on a system which would allow for them to see the action that they could perform when looking at an object. 

I don't really want to have on-screen prompts which are part of the UI, I think they tend to take you out of the experience overall so I want it to feel as natural as possible. (or as natural as it can with a huge **OPEN** text on your screen when looking at the door)

I unfortunately don't have any gameplay footage of these systems because I didn't take any at the time. At the time of writing, I've started working on the next chapter and don't want to spoil it as part of this post. 

These being level systems, lighting and shaders.