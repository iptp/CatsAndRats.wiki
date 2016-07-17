## Opening the Sample Scenario

Download the CatsAndRats repository from [here](https://github.com/iptp/CatsAndRats/archive/master.zip) and extract the zip file. Now, open Greenfoot, go to *Scenario > Open...*, go to the place where you extracted the zip file and choose the *SampleScenario* folder.

>![](main-window.png)
>
> **Figure** The main window.

Here we can see the main elements of the Greenfoot interface:
* The **world**, where we can see and interact with actors
* The **execution controls**
* The **class diagram**, that lists the scenarío's _classes_

## Classes, Subclasses and Objects

In Java, a _class_ defines how a kind of object in our program behaves. It describes what attributes it has and what things (methods) it can do. For instance, Greenfoot's **Actor** class describes what all actor objects can do, such as being placed in a world, moving, and turning.

It is possible to specialize/extend a class. We call the specialized class a _subclass_ of the original one. For instance, the **Rat** class is a subclass of the [Actor][actor-class] class. Because of that, rats can also be placed on the world, move, and turn, since rats are also actors. The subclass relationship is indicated by arrows in the class diagram.

[actor-class]: http://www.greenfoot.org/files/javadoc/greenfoot/Actor.html

## Interacing with Actors

### Actor Creation, Repositioning and Removal

To place an actor object in the world, right-click one of the subclasses of **Actor**, choose the first option (`new Rat()` for the Rat class) and click somewhere in the world. To move an actor, click and drag it do a different position. To remove an actor, rick-click it and choose the red **Remove** option.

| Exercise
|:---|
| Place at least one rat on the world.
| Move (one of) the rat(s) around. What happens if try to you drag it outside the world boundaries?

### Methods

Right-click a rat and hover your mouse over _inherited from Actor_. This a list of some of the methods that actors can use. They code is inside the **Actor** class.

#### Arguments

Click the [void move(int)][actor-move] method to call it.

[actor-move]: http://www.greenfoot.org/files/javadoc/greenfoot/Actor.html#move(int)

> ![](method-dialog.png)
>
> **Figure** The method call dialog.

To call the _move()_ method, we have to pass it an integer. This is called a _parameter_. The type and amount of parameters is specified between parentheses after the method's name. In Java, integers are called _int_.

| Exercise
|:---|
| Call the move method and fill the parameter text box with a whole number. What happens if you use a negative number?

Let's try two other methods that take an _int_ parameter, [void turn(int)][actor-turn] and [void setRotation(int)][actor-setRotation].

[actor-turn]: http://www.greenfoot.org/files/javadoc/greenfoot/Actor.html#turn(int)
[actor-setRotation]: http://www.greenfoot.org/files/javadoc/greenfoot/Actor.html#setRotation(int) 

| Exercise
|:---|
| Call the turn method. Try passing negative numbers. What happens if you pass 360 as the parameter? What about 180?
| Call the setRotation method. What happens if you pass multiples of 90? What about negative multiples of 90 9such as -90, -180, -270)?

Methods can take more than one parameter. One method that does so is [void setLocation(int, int)][actor-setLocation], that takes two integers. The first parameter corresponds to the horizontal coordinate, and the second one to the vertical coordinate.

| Exercise
|:---|
| Call the setLocation method. Try to figure out what coordinates correspond to the edges of the screen.

[actor-setLocation]: http://www.greenfoot.org/files/javadoc/greenfoot/Actor.html#setLocation(int,%20int)

#### Return Values

Previously, we learned that it's possible to pass data to methods in the form of parameters. It's also possible to get back some data from them. This data is called the _return value_ of the method. The three methods we tried before have a _void_ return type, meaning they don't return anything. Now, we are going to see methods that don't take any parameters, but give us some information about the object they are called on.

Call the [int getX()][actor-getX] method. This method returns the horizontal coordinate of the actor. The following dialog will pop up:

[actor-getX]: http://www.greenfoot.org/files/javadoc/greenfoot/Actor.html#getX()

> ![](return-dialog.png)
>
> **Figure** The method return dialog.

This message tells us the result of the method call. On the yellow rectangle, we can see the return type (int) and the return value (within the white square). Some other useful methods that return integers are [int getY()][actor-getY] and [int getRotation()][actor-getRotation].

[actor-getY]: http://www.greenfoot.org/files/javadoc/greenfoot/Actor.html#getY()
[actor-getRotation]: http://www.greenfoot.org/files/javadoc/greenfoot/Actor.html#getRotation()

Finally, let's see [boolean isAtEdge()][actor-isAtEdge]. This method returns a _boolean_. A boolean is a logical value, it can either _true_ or _false_.

[actor-isAtEdge]: http://www.greenfoot.org/files/javadoc/greenfoot/Actor.html#isAtEdge()

| Exercise
|:---|
| Call the isAtEdge method. Figure out where (the actor's location) it returns true and where it returns false.

#### World Methods

Since the world is also an object (in this case, the **MyWorld** class), it also has methods. Right-click an unoccupied space in the world and hover your mouse over _inherited from [World][world-class]_. Here, we have an alternate way of adding objects to the world: the [addObject(Actor, int, int)][world-addObject] method. The type of the first parameter is **Actor**, but all subclasses of **Actor** can be used as well. The second and third parameters are the coordinates where the actor will be placed. To create a new **Rat** object, write `new Rat()` as the first parameter.

[world-class]: http://www.greenfoot.org/files/javadoc/greenfoot/World.html
[world-addObject]: http://www.greenfoot.org/files/javadoc/greenfoot/World.html#addObject(greenfoot.Actor,%20int,%20int)

## Execution and the Act Method

| Exercise
|:---|
| Call the [void act()][actor-act] method on a rat.
| Press the **Act** button. What happens if there are many rats?
| Press the **Play** button and tweak the **Speed** slider.

As you can see, pressing the **Act** button will call the act method on all actors. The **Play** button calls act continuosly, making the game run, until **Pause** is pressed. The **Speed** slider can be used to control the speed of execution.

TODO
variables
attributes/members
if/else
while/for
subclassing
virtual methods
? objects are references
