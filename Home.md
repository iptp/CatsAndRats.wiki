
**TODO** fix figures, add subtitles
**TODO** maybe add numbering to examples and figures

## Objective

![](screenshot.png)

Throughout this tutorial, we will create a cat-and-mouse simulation scenario that demonstrates the basic concepts of the Greenfoot framework.

**TODO** (features that will be implemented)



## Downloading Greenfoot

**TODO**



## Creating your first scenario

Go to *Scenario* > *New Java Scenario...*, then choose where you want to create the scenario (for instance, in the My Documents folder), name it **CatsAndRats** and press *Create*. A folder with the same name will be created on the destination you chose. Now, download the (assets)[TODO] and place them directly into the *CatsAndRats/images* folder.

> ![](first-screen.png)
>
> **Figure**: The main Greenfoot window.

Here we can see the three main elements of the Greenfoot interface:
* The **world**, where we are going to place actors
* The **class diagram**, that we can use to access the scenario's source files
* The **execution controls**

A **class** is a "blueprint" of an entity in our system. For instance, the Rat class will describe how all rats will behave. It's possible to *extend* a class. The Rat class, for example, will be an extension of Greenfoot's **Actor** class, so it will have all the functionality of an actor.



## Modifying the sample world

Every newly-created scenario has a class called MyWorld. First, let's change its background image. Right-click *MyWorld* on the class diagram, then click *Set image...* and choose *cell.png* from *Scenario images*. You'll notice that the cell grid doesn't fit properly in the world. That's because the cell image is 60 pixels tall, and the world's height (400) is not divisible by 60. To change the world's dimensions, double-click *MyWorld*

> ![](myworld-code.png)
>
> **Figure**: The auto-generated code of MyWorld.

For now, we don't need to understand everything that's going on there. We are interested ìn `super(600, 400, 1);`. That statement initializes a MyWorld object with its dimensions. The first number tells how wide the world will be, the second one how tall, and the third the height and witdh in pixels of a single cell. Currently, it creates a 600-cell wide, 400-cell tall world, with 1x1 cells. Change the third value to 60 (to match the size of the cell.png image), and the other two to something that fits your screen.

| Exercise
|:---|
| Try different world sizes. What happens if you use zero or a negative number?

The rest of the tutorial will use an 6 by 6 world, but you can use a different size if you wish.

## Creating the Rat class

Right-click *Actor*, then click *New subclass...*. Type **Rat** in the *New class name* field, and choose the rat.png image.

> ![](creating-rat-class.png)
>
> **Figure**: The class creation window.


Before starting to code the rat, let's learn some interface controls. To add an *object* of the Rat *class*, right click Rat in the class diagram, click *new Rat()*, and then click somewhere on the world. You can add as many as you want, even on top of already existing objects. To reposition an actor, simply click and drag it. Note that objects are always aligned to the grid. An object can't occupy only half of a cell.

If you right-click a rat and hover your mouse over *inherited from Actor*, you'll see a list of *methods* that all actors can use. The `void move(int)` makes the actor move forward. Clicking that option will pop up the following screen:

> ![](https://github.com/iptp/CatsAndRats/wiki/images/method-dropdown.png)![][method-dialog]
>
> **Figure**: The method dropdown list and the method call dialog.

[method-dropdown]: https://github.com/iptp/CatsAndRats/wiki/images/method-dropdown.png
[method-dialog]:   https://github.com/iptp/CatsAndRats/wiki/images/method-dialog.png

The `move()` method takes an integer as parameter: the number of cells the actor move. A negative value, such as -1, will make it move backwards.
To make the rat move in other directions, we can use the `turn()` method. This method also takes an integer parameter: the angle.

| Exercise
|:---|
| Call the `move()` method with different values. What happens if the rat is facing the world edge?
|
| Call the `turn()` method. Test with 0, 360, and some negative values. What happens if you call the `move()` method now?

> ![](https://github.com/iptp/CatsAndRats/wiki/images/rotation.gif)
>
> **Figure**: a full rotation with the angle on the top-left.

There are two other angle-related method, `setRotation()` and `getRotation`(). The first one allows us to set the rotation to a specific value. The latter *returns* the actor's current rotation.

> ![](method-return.png)
>
> **Figure**: The method return value window.

Calling the `getRotation()` method creates a dialog that tells us the return *type* (an **int**eger) and the return value (within the white rectangle).
Another method we are going to use is `isAtEdge()`, that tells us if the actor's cell touches the world boundary or not. It returns a **boolean** value, that can be either **true** or **false**.

> ![](is-at-edge.png)
>
> **Figure**: the cells where isAtEdge() returns true.


## Making the rat act

Double-click the Rat class. Like in the **MyWorld** class, Greenfoot has generates some dummy code. There are lots of things here, the unimportantant ones will be explained shortly.

```java
import greenfoot.*;
```
This statement allows us to use all of Greenfoot's classes, such as **World** and **Actor** within this file.

```java
// (World, Actor, GreenfootImage, Greenfoot and MouseInfo)`
```
This is a comment. It has no effect on the program. It's meant for the person who's reading the code.

```java
/**
 * Write a description of class aw here.
 * 
 * @author (your name) 
 * @version (a version number or a date)
 */
```
This is a comment block used for generating documentation.


```java
class Rat extends Actor
{

}
```
The declaration of the Rat class. The `extends Actor` part is what allows us to place actors in the world, and call methods such as `move()` and `turn()`.

```java
void act
{

}
```
This is the `act()` method. This method is called if we press the *Act* button on the execution controls, and is called many times per second if we press the *Play* button. To make the rat move by itself, we call the `move()` method there:

```java
void act
{
	move(1); // move 1 cell foward
}
```

Press *Compile* (on the top left corner), and head back to the main window. 

![](rat-moving.png)

To make the rat move in a circular way, we call the `turn()` method:

```java
void act
{
	turn(90); // Turn 90 degrees clockwise
	move(1); // move 1 cell foward
}
```
