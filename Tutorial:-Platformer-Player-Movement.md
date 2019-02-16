This tutorial will walk you through adding platformer style movement to your player avatar. All you need to start is a sprite for your player avatar. If you don't want to create your own sprite, you can use the one in the tutorials folder of the toolkit.

# Setup

First, drag your sprite into the scene. You should now have a GameObject in your scene with just a SpriteRenderer attached.

![New Player](https://sarahmakesgames.files.wordpress.com/2019/02/screenshot-2019-02-16-at-13.32.27.png)

Now that we have our player, we need to think logically about what we want the player to do. For platformer movement, we need several things:

* Our player should move left or right when we press a/d or left and right arrows
* Our player should jump when we press space bar
* Our player should fall downward if there is nothing under them
* Our player should not be able to jump if they are not standing on the ground

So, let's tackle these one at a time.

# Left and Right Movement

Our first order of business is to get our player moving left and right. Movement sounds like an [[Action]]. Remember that in the Dino Toolkit, Actions can't happen by themselves and have to be triggered by an [[Activator]]. In this case, the Activator is pressing a button - or to be more precise, pressing one of two buttons. With movement there is a positive and negative button, this is called an "Axis" in Unity. So the Activator we need is not the [[InputButtonActivator]] - it is instead the [[InputAxisActivator]].

Click on your player, click on the "Add Component" button in the Inspector panel, and type in "InputAxisActivator" and add it. Your player should now have the new component. 

![InputAxisActivator](https://sarahmakesgames.files.wordpress.com/2019/02/screenshot-2019-02-16-at-13.41.26.png)

At the moment, it doesn't know what keys to pay attention to. Find the Axis Name field and set it to "Horizontal" - this is an axis set up by default in Unity to handle a/d and arrow key presses.

![Axis Name](https://sarahmakesgames.files.wordpress.com/2019/02/axisname.png)

Right now there is nothing for this Activator to trigger. What we want is when the player presses a button on the axis, the player avatar will perform an Action - move left or right. For platformer movement, we will use velocity to control movement. 

Let's add a [[SetVelocity2DAction]] component to our player avatar, in the same way we added the InputAxisActivator component above. This will automatically also add a RigidBody2D component to handle the player's physics, since our SetVelocity2DAction component requires it to work.

![SetVelocity2DAction](https://sarahmakesgames.files.wordpress.com/2019/02/screenshot-2019-02-16-at-13.45.38.png)

If you pressed play right now, your player would start falling! We don't want that just yet (we'll tackle that later in the tutorial), so on the RigidBody2D component, change the Gravity Scale field to 0.

![Gravity Zero](https://sarahmakesgames.files.wordpress.com/2019/02/screenshot-2019-02-16-at-13.48.04.png)

Let's also find the Speed field on our SetVelocity2DAction and set it to 10 - this will be a bit more obvious movement.

![Speed](https://sarahmakesgames.files.wordpress.com/2019/02/speed.png)

We now have an Action and an Activator, but they aren't hooked up! In your InputAxisActivator component, find the "OnAxisActive" Action list field. Add our SetVelocity2DAction to the list by clicking the plus button the bottom right of the action list, then dragging the Player GameObject in to the new slot. 

![InSlot](https://sarahmakesgames.files.wordpress.com/2019/02/actionlist.png)

Finally, from the dropdown list, find the SetVelocity2DAction and open its sub-list. The action we want is "ActionSetXVelocity", because X is left to right. However, this action is in the list twice! It's really important in this case that we choose the one at the top, in the "Dynamic" section. Dynamic actions have information passed to them from the Activator. In this case, it will pas along which direction key we are pressing, left or right.

![Dynamic Action](https://sarahmakesgames.files.wordpress.com/2019/02/dynamicaction.png)

Time to test it! If you press play now, you should be able to move your player avatar left and right by using a/d or the arrow keys.

![Platformer Movement Horizontal](https://sarahmakesgames.files.wordpress.com/2019/02/platformermovementhorizontal.gif)

# Falling

Before we get jumping working, let's add falling back in. All you have to do is change the RigidBody2D component's Gravity Scale field back to 1. 

![Gravity 1](https://sarahmakesgames.files.wordpress.com/2019/02/gravityone.png)

When you press play, your player avatar will fall out of the camera view.

![Falling](https://sarahmakesgames.files.wordpress.com/2019/02/platformermovementfall.gif)

That's not great - we can't see our character anymore! Let's add a simple platform in to catch them. You can use any sprite you want - in the tutorial files we have a simple pixel to use and stretch to cover most of the bottom of the screen. Just make sure the platform is big enough to walk around on.

![Platform](https://sarahmakesgames.files.wordpress.com/2019/02/screenshot-2019-02-16-at-14.26.28.png)

If you press play right now, the player will fall right through this platform. That's because neither of them have Collider components. Without Colliders, Unity doesn't know what shapes these objects are and can't use collision detection to make them bounce off eachother.

On your new platform, add a new component - a BoxCollider2D. You can edit the collider so that it fits your platform by using the Edit Collider button.

![Platform Collider](https://sarahmakesgames.files.wordpress.com/2019/02/screenshot-2019-02-16-at-14.35.42.png)

Add a Collider to your player as well. For players, the CapsuleCollider2D is a good default choice, but you can choose different Colliders based on the shape of your player. Again, make sure to edit your Collider so it matches the visual shape of your player.

![Player Collider](https://sarahmakesgames.files.wordpress.com/2019/02/screenshot-2019-02-16-at-14.35.20.png)

**Important Note:** You must use 2D style colliders, or your physics won't work properly for 2D games!

Now if you press play, your player should be caught by the platform! However, you might notice your player easily falls over if you try to move...

![Tip Over](https://sarahmakesgames.files.wordpress.com/2019/02/platformermovementtipover.gif)

This is easily fixed by adding a constraint on rotation to our RigidBody2D. This means the physics engine is not allowed to change the rotation of our player. Go to the RigidBody2D component on the player, expand the "Constraints" section, and check the "Z" box for "Freeze Rotation".

![Freeze Rotation](https://sarahmakesgames.files.wordpress.com/2019/02/freezerotation.png)

Now if you press play, your player should fall and be caught by the platform!

![Caught](https://sarahmakesgames.files.wordpress.com/2019/02/platformermovementcatch.gif)

#Jumping

