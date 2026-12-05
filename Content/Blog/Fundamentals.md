---
title: Fundamentals
lead: Getting some of the basics down
published: 2026-09-14

tags: [ UBS, Godot, C#, .Net ]
cover: media/GamePortfolio/BoomerShooter/Fundamentals.png
---

## Sch-moooovement 
Movement is a big part of a boomer shooter. You gotta go fast and you gotta feel fast. 
Naturally, it's the first thing I started with when making this. 

I wanted movement that felt good, the first iteration is as simple as it comes. Moving forward, back, left and right. 
Making someone move in such a way is easy enough to do hook up the input, move in the corresponding direction and off you pop. 

But it lacks something. It feels static, like not enough feedback is given for the direction you're moving in. 
This is where I first started playing around with camera tilting. I started using tweening to animate a smooth transition from a "tilted" state to a non tilted state and it'll apply these when the character is moving. 

![Camera Comparison](https://youtu.be/8LwClBhI0RU)

Straight away you can feel the difference, it's only a subtle tilt and this naturally introduces its own challenges since when I was developing this since initially I had a hitscan line beaming out of the characters face to be the shot so that had to change since it tilted with the camera. Not ideal. 

Only thing left is getting a decent jump. There is a jump mechanic which I have implemented but it's quite small at the moment. I'm imagining it'll just need to go a touch higher but want to spend time making sure it feels right rather than just going up.

# Guns, lot's of guns.
As you'd imagine, a shooter more often than not, needs guns. I've implemented a system where I can switch between three guns, complete with a simple weapon tween.

At the moment it's just three basic weapons, a pistol, a machine pistol and a double barreled shotgun. (complete with beautiful placeholder 3D models).

Each weapon inherits from a generic `Weapon` class which has all the things you'd expect. Magazine size, current shots left, reload times, fire rates etc. This was done intentionally since the vast majority of weapons will follow this pattern.

Each implemented weapon then just inherits from that `Weapon` class and then can implement it's own custom logic. For instance a shotgun will file a shot with spread, so it needs to account for having multiple projectiles from a single click that go in random directions.
A pistol on the other hand can fire a single projectile which might not need to care about randomised angles. 

This also means that the likes of ammo tracking etc, is done all in one class instead of across multiple keeping the code neat and tidy.

This could come back to bite me later down the line as the game continues to develop but for now it's easy to maintain, readable and clearly defining responsibility, so I'm happy.