---
title: Physics
lead: Batting barrels and chain links
published: 2026-10-21

tags: [ UBS, Godot, C#, .Net ]
---

## Barrel bonking
Now that the movement is in a pretty good place I decided to start just making a test level so that I could use it as my main "playground" for iterating on mechanics. After mucking about with the geometry more I realised that it was all feeling rather static. Which, of course it would, everything is completely static. 

So I decided to start mucking about with `RigidBody3D`, Godot's physics system. First thing I decided to try it on was a barrel. Nothing fancy, just the classic, chest high object which would go flying when it was hit (or be shot to explode).

# That's great but without lights how can I see physics?

Great question, reader. With lights of course! Well, lanterns... Might seem like a weird thing to go to next but it makes sense in the context of the theme. This was an interesting challenge because it had to be connected to something and still allow for physics when colliding with it. 

I decided to use chain links where there is a single, invisible object wherever I place the game object overall. This allows me in editor to place the "connection" point to the static object. At runtime, the script for the object will create the actual chain mechanism iteratively, so I'm able to decide how many links there are, how far apart they should be etc. 

It took probably much longer than it should have but I was really happy with the outcome of it overall.

Can have short bois: 
![Short boi](media/GamePortfolio/BoomerShooter/ShortBoi.png)

Can have long bois: 
![Long boi](media/GamePortfolio/BoomerShooter/LongBoi.png)

Or _really really_ long bois: 
![Really long boi](media/GamePortfolio/BoomerShooter/ReallyLongBoi.png)

As you'd imagine, bumping into them will also cause them to go flying and return to their original position. (again, fitting the ever elusive theme 😉)

Check them out in engine here: 
![](https://youtu.be/azSQxbfNi7E)

# What's next? 
Well, now we have this sort of stuff in place, it means we can actually start working on interactions. And by interactions I specifically mean "I kick this thing across the room".👟