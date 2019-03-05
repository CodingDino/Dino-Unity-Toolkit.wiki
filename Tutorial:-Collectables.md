In this tutorial, you will learn how to create collectables that get "picked up" when the player touches them. In this case, we'll use coins as an example. We'll accomplish picking up the coins by destroying them when the player touches them.

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Collectables10.gif)

This tutorial requires a moving player using something like the [[Tutorial: Platformer Player Movement]]. It also requires a coin sprite with a 2D collider attached to it. Example assets are provided in the tutorial package.

Before we start, let's clearly state our goal behaviour:

> "Pick up" the coin touched whenever the player touches the coin.

# Action

In the stated goal behaviour above, the first part of the sentence describes the [[Action]] that should occur:

> "Pick up" the coin touched...

Our action is to pick up the coin. We accomplish this by destroying the coin GameObject in the scene, which will cause it to disappear. This is done using a [[DestroyObjectAction]] component. This component is used to destroy a specified GameObject in the scene.

Drag your player into the scene if they are not already present, and add the DestroyObjectAction to the player.

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Collectables01.png)

The action is now all ready to use - but as always, it must be triggered by an [[Activator]] in order to actually happen.


# Activator

In the stated goal behaviour above, the second part of the sentence describes the Activator condition:

> ...whenever the player touches the coin.

So, we want an activator that will do something when the player touches a specific object. For this, we'll use the [[OnTrigger2DActivator]]. We use the "Trigger" activator instead of the [[OnCollision2DActivator]] because we don't want the coins to block the player's movement.

Add the OnTrigger2DActivator component to your player. 

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Collectables02.png)

You'll notice this activator has some condition fields. We'll use those to make sure we only destroy an object that we touch if it is, in fact, a _**coin**_. We wouldn't want it destroying everything we touched!

Check the "Check Tag" box and type "Coin" into the "Target Tag" field that appears. This means that the Activator will only trigger if the thing that bumped into the player has the "Coin" tag. Note that this must match EXACTLY with the spelling and capitalisation for the tag on the object in order to work.

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Collectables03.png)

Now we need to set up our coin so it can be collected. Drag the coin sprite into the scene and attach a 2D collider to it, such as a CircleCollider. On the collider component, check the "Is Trigger" box to ensure our coin won't make the player stop when the player runs into it.

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Collectables04.png)

We should add the "Coin" tag to our coin - otherwise our Activator will never trigger the Action! Select your coin and click the "Tag" dropdown in the top left of the inspector.

There is no coin in the list! We need to add it, so click "Add Tag...".

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Collectables05.png)

You will be taken to a list of the custom tags currently used by your project. Click the + button to add a new tag.

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Collectables06.png)

Type in "Coin" as the name for your tag, and click "Save". Note that this must match EXACTLY with the spelling and capitalisation for the tag being checked by your Activator to work.

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Collectables07.png)

We have created the new tag, but we haven't actually set it on our coin yet! Click back on your coin object. Click on the "Tag" dropdown again in the top left. "Coin" should now be there as an option - select it.

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Collectables08.png)

Now our coin and our conditions are all set up. All we need to do is add the actual connection between our Activator and our Action.

Click back on the player. Add a new action to the "On Trigger Enter Actions" list. Drag the player GameObject into the GameObject slot for the action, then open the dropdown. Select DestroyObject > ActionDestroyObject.

_**IMPORTANT:**_ Choose the "Dynamic" version of this action - at the top of the list. The Dynamic version will pass information from the Activator to the Action. In this case, it will pass along what GameObject should be destroyed - namely, the one we bumped into!

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Collectables09.png)

# Testing

If you did the above steps correctly, you should now be able to run your scene, move your player onto the coin, and the coin should disappear. Try it out!

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Tutorials/Collectables10.gif)

Next up, try adding a scoring system to your coins in the [[Tutorial: Score]]!
