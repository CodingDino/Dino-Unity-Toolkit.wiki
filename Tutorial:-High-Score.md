In this tutorial, you will learn how to compare the player's current score with a saved High Score, and how to overwrite the high score if the player's score is higher. We'll accomplish this by using a special type of component, a [[Comparison]], which is a combination of an [[Action]] and an [[Activator]] and which will let us make a decision by comparing two different values. In our case, these values will come from [[Data]] components.

TODO: IMAGE

This tutorial requires a persistent score system such as the one from [[Tutorial: Persistent Score]]. To begin, create a "win screen" (see [[Tutorial: Win Screen]] for more information on how to do this) and display the player's score there, just as you did in the second level from the Persistent Score tutorial.

Before we start, let's clearly state our goal behaviour:

> If our player's score is higher than the saved High Score, replace the High Score with the player's current score and display a congratulatory message.

This can be seen as one activator and two actions. However, before we can dive into these, we need to create our high score GameObject and get it loading a value.

# High Score GameObject

The high score GameObject is virtually identical to our normal score GameObject. In fact, the easiest way to set it up is to just duplicate the score's GameObject and change the Save ID!

Select your score's GameObject and duplicate it (either right click > Duplicate or use CTRL + D). Rename your new GameObject to "High Score" or something similar. Find the IntData component on your new GameObject and change the SaveID to "HiScore" or something similar.

TODO: Image

With this high score GameObject created, we can now start setting up our Actions and Activators

# Action 1 - Save New Score

Our first [[Action]] requires us to save our new score as a high score:

> ...replace the High Score with the player's current score...

To do this, we simply need to use two Actions already on the [[IntData]] component of our HighScore: **ActionSetValue()** and **ActionSaveValue()**. 

What this means right now is that we have no extra components that need to be added to make this Action work.

# Action 2 - Display Message

We'll look at the last action first, since it is the simplest:

>...display a congratulatory message.

Let's create a text object to use to congratulate the player! Create a new GameObject with a Text component on it by selecting from the menu Game Object > UI > Text. Rename the object to be something like "Congrats Message". Edit the Text to say something like "NEW HI SCORE!" and place it in the centre of the screen.

TODO: Image

Next, let's figure out how we will display our message. The easiest way is to just disable our Congrats object until we want it, then enable it using an [[EnableObjectAction]], which we can later trigger from an Activator. 

Select your Congrats object. Click "Add Component" and select "Dino Toolkit > Action > EnableObjectAction". The object is now ready to be enabled or disabled by an Activator!

TODO: Image

# Activator - Comparison

It looks like all we need now is an [[Activator]] to finish our goal behaviour:

> If our player's score is higher than the saved High Score...

What we will actually use is a special type of component from the Dino Toolkit called a [[Comparison]]. Comparisons, like Data, act like both Actions and Activators. They need to be triggered like an Action, but they themselves also trigger other Actions, like Activators.

In our case, we'll be comparing two IntData components, so we need an IntComparison.

1. Select your "High Score" GameObject.

1. Click **Add Component** and select **Dino Toolkit > Comparisons > IntComparison**

     TODO: IMAGE

1. Go to your new **IntComparison** component on your "High Score" GameObject

1. Make sure **Standard Type** is set to "DATA".

     _This means we'll be comparing to an IntData instead of a raw typed in number._

1. Find the **Standard Data** slot and drag the high score's GameObject into the slot.

     _This means we will be comparing to the high score IntData's value._

     TODO: IMAGE

1.  Test
