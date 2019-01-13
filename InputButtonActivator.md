The InputButtonActivator component triggers an action whenever a specified button is pressed.

This is an [[Activator]] component, and does nothing on its own, instead triggering a linked [[Action]] component. Actions and Activators make up the core system for the **Fife College Drag 'n Drop Toolkit**.

*Image: An InputActionActivator set up to print some text to the console.*

![](https://sarahmakesgames.files.wordpress.com/2019/01/inputbuttonactivator-e1547401476370.png)


## Properties

| Parameter:   | Description:  |
| :----------- | :------------ | 
| _Button_     | The button the player must press to activate these actions. Button must be set up in Unity's [InputManager](https://docs.unity3d.com/Manual/class-InputManager.html) and must match the name EXACTLY.  |
| _Press Type_ | What part of the button press acts as the trigger? Options are PRESS, HOLD, or RELEASE. |
| _Cooldown_ | How frequently can this activation happen, in seconds? Use 0 for no limit. |
| _Actions_ | These are the actions which will be triggered when the above conditions are met. |

Press type determines what part of the button press to activate on. Possible types include:
- PRESS - Only activates when button is first pressed down.
- HOLD - Activates every frame the button is held down.
- RELEASE - Only activates when  a button is released.