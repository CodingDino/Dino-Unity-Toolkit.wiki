In this tutorial, you will learn how to keep track of how many items a player has picked up as score. In this case, we'll use a coin as an example. We'll accomplish this by keeping track of the score using a [[Data]] component, and displaying the contents of that data to the screen using Unity's UI system.

This tutorial requires a moving player using something like the [[Tutorial: Platformer Player Movement]]. It also requires a collectable like those in the [[Tutorial: Collectables]]. Example assets are provided in the tutorial package.

Before we start, let's clearly state our goal behaviour:

> Add to a score whenever the player picks up a coin, and display the score to the screen.

# Action - Add to Score

In the stated goal behaviour above, the first part of the sentence describes an [[Action]] that should occur:

> Add to a score...

Out action is to add to some score value. We can do this using an [[IntData]] component. [[Data]] components are a special type of component that are both [[Action]] and [[Activator]]. In this case, it will act as an Action, as we will be adding to it.

Our IntData will be added to a GameObject that will display our score. We can create that GameObject using the GameObject menu > UI > Text.

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Score01.png)

This will create a new GameObject called Canvas, which will hold all of your UI (user interface) type objects. It will also create a Text GameObject as a child of the Canvas. The Text GameObject is the one we'll be using for our score - so go ahead and rename it to "Score" now. 

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Score02.png)

Our Score GameObject will already have a Text component attached. This controls what text is written to the screen. Let's change it to just display the number "0". 

- TO FINISH - 
