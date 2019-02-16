This tutorial will walk you through adding platformer style movement to your player avatar. All you need to start is a sprite for your player avatar. If you don't want to create your own sprite, you can use the one in the tutorials folder of the toolkit.

### Setup

First, drag your sprite into the scene. You should now have a GameObject in your scene with just a SpriteRenderer attached.

![New Player](https://sarahmakesgames.files.wordpress.com/2019/02/screenshot-2019-02-16-at-13.32.27.png)

Now that we have our player, we need to think logically about what we want the player to do. For platformer movement, we need several things:

* Our player should move left or right when we press a/d or left and right arrows
* Our player should jump when we press space bar
* Our player should fall downward if there is nothing under them
* Our player should not be able to jump if they are not standing on the ground

So, let's tackle these one at a time.

### Left and Right Movement

Our first order of business is to get our player moving left and right. Movement sounds like an [[Action]]. Remember that in the Dino Toolkit, Actions can't happen by themselves and have to be triggered by an [[Activator]]. In this case, the Activator is pressing a button - or to be more precise, pressing one of two buttons. With movement there is a positive and negative button, this is called an "Axis" in Unity. So the Activator we need is not the [[InputButtonActivator]] - it is instead the [[InputAxisActivator]].

Click on your player, click on the "Add Component" button in the Inspector panel, and type in "InputAxisActivator" and add it. Your player should now have the new component.

![InputAxisActivator](https://sarahmakesgames.files.wordpress.com/2019/02/screenshot-2019-02-16-at-13.41.26.png)