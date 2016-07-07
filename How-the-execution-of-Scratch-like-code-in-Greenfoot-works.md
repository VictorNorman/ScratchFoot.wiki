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