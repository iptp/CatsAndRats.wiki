## Opening the Sample Scenario

Download the CatsAndRats repository from [here](https://github.com/iptp/CatsAndRats/archive/master.zip) and extract the zip file. Now, open Greenfoot, go to *Scenario > Open...*, go to the place where you extracted the zip file and choose the *SampleScenario* folder.

>![](main-window.png)
>
> **Figure** The main window.

Here we can see the main elements of the Greenfoot interface:
* The **world**, where we can see and interact with the scenario
* The **execution controls**
* The **class diagram**, that lists the scenarío's _classes_

## Classes, Subclasses and Objects

In Java, a _class_ defines how a kind of object in our program behaves, describind what attributes and methods (things it can do) it has. For instance, Greenfoot's **Actor** class describes what actor objects can do, such as being placed in a world, moving, and turning.

It is possible to specialize/extend a class. We call the specialized class a _subclass_ of the original one. For instance, the **Rat** class is a subclass of the **Actor** class. Because of that, rats can also be placed on a world, move, and turn, as they are also actors. The subclass relationship is indicated by arrows in the class diagram.

## Interacing with Actors

### Actor creation and repositioning

To place an actor object in the world, right-click one of the subclasses of Actor, choose the first option (e.g. `new Rat()` for the rat class) and click somewhere in the world. To move an actor, click and drag it do a different position. Note that actors cannot be placed outside the world boundaries.

| Exercise
|:---|
| Place at least one rat on the world.
| Move (one of) the rat(s) around. What happens if you drag it outside the world boundaries?


### Methods

Right-click a rat and hover your mouse over _inherited from Actor_. This a list of some of the methods that Rat objects can use. As the description implies, they come from the Actor class.

#### Arguments

Click the [void move(int)][actor-move] method to call it.

[actor-move]: http://www.greenfoot.org/files/javadoc/greenfoot/Actor.html#move(int)

> ![][method-dialog.png]
>
> **Figure** The method call dialog.

To call the _move()_ method, we have to pass it an integer. This is called a _parameter_. The type and amount of parameters is specified between parentheses after the method's name. In this case, _int_ is the way integers are called in Java.

| Exercise
|:---|
| Call the move method and fill the parameter text box with a whole number. What happens if you use a negative number?

Let's try another method that takes an _int_ parameter, [void turn(int)][actor-turn]

[actor-turn]: http://www.greenfoot.org/files/javadoc/greenfoot/Actor.html#turn(int)

| Exercise
|:---|
| Call the turn method. Try passing a negative number again. What happens if you pass 360 as the parameter? What about 180?

#### Return values

> ![][return-dialog.png]
>
> **Figure** The method return dialog.

#### World Methods

## Execution and the Act Method
