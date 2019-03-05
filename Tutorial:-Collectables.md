In this tutorial, you will learn how to create collectables that get "picked up" when the player touches them. In this case, we'll use coins as an example. We'll accomplish picking up the coins by destroying them when the player touches them.

This tutorial requires a moving player using something like the [[Tutorial: Platformer Player Movement]]. It also requires a coin sprite with a 2D collider attached to it. Example assets are provided in the tutorial package.

Before we start, let's clearly state our goal behaviour:

> "Pick up" the coin touched whenever the player touches the coin.

# Action

In the stated goal behaviour above, the first part of the sentence describes the [[Action]] that should occur:

> "Pick up" the coin touched...

Our action is to pick up the coin. We accomplish this by destroying the coin GameObject in the scene, which will cause it to disappear. This is done using a [[DestroyObjectAction]] component. This component is used to destroy a specified GameObject in the scene.

Drag your coin sprite into the scene, and attach a collider to it such as a CircleCollider. Now add the DestroyObjectAction component to the spikes.
