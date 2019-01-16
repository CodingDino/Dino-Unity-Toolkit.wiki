The **InputButtonActivator** component triggers an action whenever a specified button is pressed. Input buttons can be keyboard buttons, mouse buttons, or gamepad buttons, and are used to control things like jumping or attacking - anything that has a simply on/off value. They can be set up in Unity's [InputManager](https://docs.unity3d.com/Manual/class-InputManager.html).

This is an [[Activator]] component, and does nothing on its own, instead triggering a linked [[Action]] component. Actions and Activators make up the core system for the **Fife College Drag 'n Drop Toolkit**.

*Image: An InputButtonActivator set up to print some text to the console.*

![](https://sarahmakesgames.files.wordpress.com/2019/01/inputbuttonactivator2-e1547412090464.png)


## Properties

### Conditions

These are the conditions which must be met in order for the actions to be triggered.

| Parameter:   | Description:  |
| :----------- | :------------ | 
| _Button_     | The button the player must press to activate these actions. Button must be set up in Unity's [InputManager](https://docs.unity3d.com/Manual/class-InputManager.html) and must match the name EXACTLY.  |
| _Cooldown_ | How frequently can this activation happen, in seconds? Use 0 for no limit. |

### Actions

These are the lists of actions that will be activated when the above conditions are met

| Parameter:   | Description:  |
| :----------- | :------------ | 
| _On Button Pressed ()_ | Activates when button is first pressed down. |
| _On Button Held ()_ | Activates every frame the button is held down. |
| _On Button Released ()_ | Activates when the button is released. |