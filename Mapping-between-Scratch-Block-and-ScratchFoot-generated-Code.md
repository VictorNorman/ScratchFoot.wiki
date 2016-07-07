
# Scratch block and corresponding generated Java code.

## Event blocks

![](http://vignette2.wikia.nocookie.net/scratch/images/e/e7/Whenflagclicked.gif/revision/latest?cb=20100409180602) 

In the constructor ```whenFlagClicked("whenFlagClickedCb0");```
This function will also be generated in the Sprite:
```java 
public void whenFlagClickedCb0(Sequence s) {
    // Code here from the block.
}
```
-----------
![](http://vignette2.wikia.nocookie.net/scratch/images/1/13/When_clicked.gif/revision/latest?cb=20100418174621)

In the constructor ```whenSpriteClicked("whenSpriteClickedCb0");```
This function will also be generated in the Sprite:
```java
public void whenSpriteClickedCb0(Sequence s) {
    // Code here from the block.
}
```
-----------
![](http://vignette1.wikia.nocookie.net/scratch/images/9/92/When_%28%29_Key_Pressed.png/revision/latest?cb=20100418081020)

In the constructor ```whenKeyPressed("KeyName", "whenKeyNamePressedCb0");``` where KeyName is the Greenfoot key name (e.g., "Up" for the up arrow.)
This function will also be generated in the Sprite:
```java
public void whenKeyNamePressedCb0(Sequence s) {
    // Code here from the block.
}
```
-----------
![](http://vignette2.wikia.nocookie.net/scratch/images/1/18/The_-when_I_receive_-_-%29_block.png/revision/latest?cb=20100314081301)

In the constructor ```whenRecvMessage("Message", "whenIReceiveMessageCb0");``` where Message is the message used in Scratch.
This function will also be generated in the Sprite:
```java
public void whenIReceiveMessageCb0(Sequence s) {
    // Code here from the block.
}
```
-----------
![](http://i.imgur.com/w4WI3ua.png)

In the constructor ```whenIStartAsAClone("whenIStartAsACloneCb0");```

This function will also be generated in the Sprite:
```java
public void whenIStartAsACloneCb0(Sequence s) {
    // Code here from the block.
}
```
-----------

## Control blocks

![](http://i.imgur.com/B0hTfDi.png)

```wait(s, 1);```

Always pass the parameters ```s```.  The second parameter is the time in seconds, and maybe a floating point number, e.g., 3.5.

Note that when you use this, the number Speed specified in the Greenfoot GUI will be ignored.  That is, the call will not return until the number of seconds has passed, regardless of the execution Speed.

------------
![](http://i.imgur.com/wixFXWb.png)

```java
while (true)      // forever loop
{
    // forever loop block generated here
    yield(s);     // allow other sequences to run
}
```

**Always** leave the ```yield(s);``` call in the loop.  If this is removed, no other scripts will run.

-------------

![](http://i.imgur.com/1JXV62R.png)
```java
for (int i = 0; i < VALUE; i++) 
{
    // block code generated here
    yield(s);     // allow other sequences to run 
}
```

**Always** leave the ```yield(s);``` call in the loop.  If this is removed, no other scripts will run.

If you use nested repeat blocks, you will need to replace the index variable name ```i``` with another variable name.

-----------------

![](http://i.imgur.com/i8NfeDU.png)
```java
if (BOOLEAN EXPRESSION) 
{
    // block code generated here
}
```

------------------
![](http://i.imgur.com/TNiJ8un.png)
```java
if (BOOLEAN EXPRESSION) 
{
    // block code generated here
} 
else 
{
    // block code generated here
}
```
---------------------
![](http://i.imgur.com/zdvVhIo.png)
```java
while (true) {
    if (BOOLEAN EXPRESSION)
        break;
    yield(s);
}
```
**Always** leave the ```yield(s);``` call in the loop.  If this is removed, no other scripts will run.

-------------

![](http://i.imgur.com/a2IHqJU.png)
```java
while (! BOOLEAN EXPRESSION) {
    // block code generated here
    yield(s);
}
```
**Always** leave the ```yield(s);``` call in the loop.  If this is removed, no other scripts will run.

-------------

![](http://i.imgur.com/UsXE83Y.png)

```stopAll();``` or ```stopThisScript();``` or ```stopOtherScriptsInSprite();``` depending on the choice.

-------------

![](http://i.imgur.com/8YmKr7F.png)

```createCloneOfMyself();``` or ```createCloneOf("SpriteName");``` depending on the choice.

--------------

![](http://i.imgur.com/vnG1AYS.png)

```java
deleteThisClone();
```

--------------
