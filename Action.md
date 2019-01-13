An **Action** is a type of component from the **Fife College Drag n Drop Toolkit**. Actions don't do anything by themselves - rather, they are bits of game functionality waiting to be triggered by an [[Activator]] component.

For example, you might want to make your character jump when a button is pressed. To do that, you would attach an [[ApplyForce2DAction]] component to your character. By itself, this component would not do anything - to actually make the jump happen, you would also need an [[InputButtonActivator]], which you would hook up the the ApplyForceAction and give a specific button to jump. 

By combining Actions and Activators, you can make almost anything happen in your game!