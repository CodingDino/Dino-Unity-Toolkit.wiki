An **Action** is a type of component from the **Fife College Drag n Drop Toolkit**. Actions don't do anything by themselves - rather, they are bits of game functionality waiting to be triggered by an [[Activator]] component.

For example, you might want to make your character jump when a button is pressed. To do that, you would attach an [[ApplyForce2DAction]] component to your character. By itself, this component would not do anything - to actually make the jump happen, you would also need an [[InputButtonActivator]], which you would hook up the the ApplyForceAction and give a specific button to jump. 

*Image: ApplyForce2DAction attached to a player.*

![](https://sarahmakesgames.files.wordpress.com/2019/01/applyforce2daction-e1547417400806.png)

*Image: InputButtonActivator set to listen for the "Jump" button, and hooked up to the Player and the ApplyForce2DAction.*

![](https://sarahmakesgames.files.wordpress.com/2019/01/inputbuttonactivator3-e1547417855614.png)

*Image: InputButtonActivator senses the button press and tells ApplyForce2DAction to push the player up into the air.*

![](https://sarahmakesgames.files.wordpress.com/2019/01/applyforce2dactionvid.gif)

By combining Actions and Activators, you can make almost anything happen in your game!