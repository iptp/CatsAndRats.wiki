## Objective

![](screenshot.png)

Throughout this tutorial, we will create a cat-and-mouse game that demonstrates the basic concepts of the Greenfoot framework.

**TODO** (features that will be implemented)



## Downloading Greenfoot

**TODO**



## Creating Your First Scenario

Go to *Scenario* > *New Java Scenario...*, then choose where you want to create the scenario (for instance, in the My Documents folder), name it **CatsAndRats** and press *Create*. A folder with the same name will be created on the destination you chose. Now, download the (assets)[TODO] and place them directly into the *CatsAndRats/images* folder.

> ![](first-screen.png)
>
> **Figure** The main Greenfoot window.

Here we can see the three main elements of the Greenfoot interface:
* The **world**, where we are going to place actors
* The **class diagram**, that we can use to access the scenario's source files
* The **execution controls**

In Java, code is contained within *classes*. A *class* is a kind of object in our system. For instance, the Rat class contains the attributes that a all rats can do. It is possible to extend and redefine of a class by creating a *subclass* from it. The Rat class will be a subclass of Actor, so all rats are also actors and inherit all of Actor's attributes. The class diagram is a list of the scenario's classes. The arrows indicate subclassing.

# Modifying the Sample World

First, let's change the world's background image. Right-click *MyWorld* on the class diagram, then click *Set image...* and choose *cell.png* from *Scenario images*. You'll notice that the cell grid doesn't fit properly in the world. That's because the cell image is 60 pixels tall, and the world's height (400) is not divisible by 60. To change the world's dimensions, double-click *MyWorld*

> ![](myworld-code.png)
>
> **Figure** The auto-generated code of MyWorld.

...

The statement `super(600, 400, 1);` determines the dimensions of the world. The first and second numbers tell how many cells wide and tall, respectively, the world will be. The third number is the height and width, in pixels, of a single cell. Currently, it creates a 600-cell wide, 400-cell tall world, with 1x1 cells. Change the third value to 60, to match the size of the cell.png image, and the other two to small values below 10.

| Exercise
|:---|
| Try different world sizes. What happens if you use zero or a negative number?

The rest of the tutorial will use an 6 by 6 world.

## Creating the Rat Class

Right-click *Actor*, then click *New subclass...*. Type **Rat** in the *New class name* field, and choose the rat.png image.

> ![](creating-rat-class.png)
>
> **Figure** The class creation window.


To create an *object* of the Rat class, right click Rat in the class diagram, click *new Rat()*, and then click somewhere on the world. You can add as many as you want, even on top of already existing objects. To reposition an actor, simply click and drag it. Note that objects are always aligned to the grid. An object can't occupy only half of a cell.

Right-click a rat and hover your mouse over *inherited from Actor*. You'll see a list of *methods* that actors can use. Call the `void move(int)` method.

## Arguments


> ![][method-dropdown] ![][method-dialog]
>
> **Figure**: The method dropdown list and the method call dialog.

[method-dropdown]: https://github.com/iptp/CatsAndRats/wiki/images/method-dropdown.png
[method-dialog]:   https://github.com/iptp/CatsAndRats/wiki/images/method-dialog.png

The `move()` method takes an integer as parameter: the number of cells the actor move. A negative value, such as -1, will make it move backwards.
The `turn()` and `setRotation()` methods can be used to change the rat's facing direction. These methods also take an integer parameter: the angle.

| Exercise
|:---|
| Call the `move()` method with different values. What happens if the rat is facing the world edge?
| Call the `turn()` method. Test with 0, 360, and some negative values. What happens if you call the `move()` method now?
| Do the same with the `setRotation()` method. |

> ![](https://github.com/iptp/CatsAndRats/wiki/images/rotation.gif)
>
> **Figure** A full rotation with the angle on the top-left.

The `getRotation()` method returns the actor's current facing angle:

> ![](method-return.png)
>
> **Figure** The method return value window.

The `setLocation()` method. This one takes two arguments: the X and Y coordinates.
To retrieve those coordinates, we can use 

## ?

Double-click the Rat class. Like in the **MyWorld** class, Greenfoot has generates some dummy code. There are lots of things here, the unimportantant ones will be explained shortly.

```java
import greenfoot.*;
```

This statement allows us to use all of Greenfoot's classes, such as **World** and **Actor** within this file.

```java
// (World, Actor, GreenfootImage, Greenfoot and MouseInfo)`
```

This is a comment. It has no effect on the program.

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

The declaration of the Rat class. The `extends Actor` part is what allows us to place rats in the world, and call methods such as `move()` and `turn()`.

```java
public void act()
{

}
```

This is the `act()` method. The first line is the method's *signature*, and the { } block is its body. `act()`'s signature specifies that:
* `public`: it may be called outside the rat class
* `void`: it has no return value
* `()`: it takes no parameters

## Calling Methods

```java
public void act()
{
	move(1); // move 1 cell forward
}
```

Press *Compile* (on the top left corner), head back to the main window and add a rat to the world.

| Exercise
|---|
| What does the *Act* button do? What happens if there are many rats?
| What does the *Play* button do? What happens if you adjust the *Speed* slider?

To make the rat move in a circular way, we can use the `turn()` method:

```java
public void act()
{
	turn(90); // Turn 90 degrees clockwise
	move(1);
}
```

> ![](rat-circling.gif)
>
> **Figure** A rat moving and turning.

## Variables

A variable stores data of some type. To declare a variable:

```java
type name;
type name = expression;
```

For instance, to declare a variable called *speed* of type **int**eger,:

```java
int speed;

```

To initialize it to 5:

```java
int speed = 5;

```

We can then modify and/or use the value stored in *speed*:

```java
public void act()
{
	// Initialize speed with the value 3
	int speed = 3;

	// Assigning 10 to speed
	speed = 10;

	// Creating another variable named x, initialed to 5
	int x = 5;

	// The value stored in x (5) is copied to speed
	speed = x;

	// speed is still 5; changing x won't change speed
	x = 1;

	// The value stored in speed (5) is copied to x
	x = speed;

	// We can use mathemathical operations
	speed = (11 - 5) / 6;

	// Passing a variable as a parameter
	move(speed);
}
```

In this tutorial we'll be dealing mostly with integers. They support the following operations:

| Operator | Notes |
|---|:---|
| `a + b` | Addition. |
| `a - b` | Subtraction. Negative numbers are allowed. |
| `a * b` | Multiplication. |
| `a / b` | Division. If a and b are integers, the result is rounded down to an integer. |
| `a % b` | The remainder of dividing a by b. |

These operators have the usual precedence: multiplication, division and remainder come before addition and subtraction.
As shown before, you can use parentheses to change precedence:
```
2 + 4 / 2      equals    4
(2 + 4) / 2    equals    3
```

## Conditionals

What if we want something to be executed only if a condition is met? For instance, what if we want the rat to turn only if it is touching an edge? We can use an *if statement* for that:

```java
public void act()
{
	if(isAtEdge())
	{
		// this statement is only executed if isAtEdge() returns true
		turn(90);
	}

	move(1);
}
```

The *condition* is written within the ( ) block, and the code within the { } block.

An if statement can be followed by an *else statement*:

```java
public void act()
{
	if(isAtEdge())
	{
		turn(90);
	}
	else // if the rat is not at an edge
	{
		turn(15); // turn 15 degrees
	}

	move(1);
}
```

It's possible to chain multiple if and else statements:
```java
if(...)
{
	...
}
else if(...)
{
	...
}
else
{
	...
}
```

| Operator | Meaning |
|---|:---|
| `x == y` | does x equal y? |
| `x != y` | is x different than y? |
| `x < y`  | is x less than y? |
| `x > y`  | is x greater than y? |
| `x <= y` | is x less than or equal to y? |
| `x >= y` | is x greater than or equal to y? |
