## Background

Scratch and Greenfoot share many similarities:

* They both have a 2-dimensional "canvas".
* Sprites/Actors are associated with images.
* Basic movement and sensing are similar: Sprites/Actors can be moved to locations, turned to point in different directions, can sense if they are touching the edge or each other, can react to keypresses and mouse clicks, etc.
* Sounds can be played.

While on the surface Scratch and Greenfoot look very similar, their execution models differ greatly.  

* Scratch seems to execute all scripts in parallel.  Multiple forever loops just seem to run at the same time, along with "event handlers", like scripts that are started when a key is pressed or the stage is clicked.
* Greenfoot calls each Actor's ```act()``` method once each "tick".

Making Greenfoot behave the way that Scratch programmers are used to is difficult.  Consider code like this:

![](http://i.imgur.com/3dGGlnv.png?1)

The code has basically two parts: an initialization section followed by a forever loop.

In Greenfoot, we might code this up by creating a constructor for the Actor (something that isn't there by default) and putting the initialization code in the constructor, and then putting the statements inside the forever loop into the act() code.  That's a very different model than students are used to.

Even worse, how do you code this up in Greenfoot?

![](http://i.imgur.com/exuwFOU.png?1)

If the following were possible, would you write something like
```
move(3);
turn(45);
wait(1);
```
in the ```act()``` method?  If you try that, you'll see that it does not produce the same behavior as in Scratch.



