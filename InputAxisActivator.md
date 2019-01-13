The InputAxisActivator component triggers an action whenever a specified input axis is used. Input axis are two linked inputs, such as two keys (a-d and w-s or the arrow keys), opposite values on a D-Pad, thumb-sticks, or a pair of shoulder triggers on a gamepad. They are used to control things like character movement - anything that has a positive and negative side. They can be set up in Unity's [InputManager](https://docs.unity3d.com/Manual/class-InputManager.html).

This is an [[Activator]] component, and does nothing on its own, instead triggering a linked [[Action]] component. Actions and Activators make up the core system for the **Fife College Drag 'n Drop Toolkit**.

*Image: An InputAxisActivator set up to move a character left or right.*

![](https://sarahmakesgames.files.wordpress.com/2019/01/inputaxisactivator2-e1547413460477.png)

## Properties

### Conditions

These are the conditions which must be met in order for the actions to be triggered.

| Parameter:   | Description:  |
| :----------- | :------------ | 
| _Axis Name_  | The axis the player must use to activate these actions. Axis must be set up in Unity's [InputManager](https://docs.unity3d.com/Manual/class-InputManager.html) and must match the name EXACTLY.  |
| _Cooldown_ | How frequently can this activation happen, in seconds? Use 0 for no limit. |

### Actions

These are the lists of actions that will be activated when the above conditions are met

| Parameter:   | Description:  |
| :----------- | :------------ | 
| _On Axis Changed ()_ | Activates when the axis changes from its previous value. |
| _On Axis Start ()_ | Activates when the axis becomes non-zero. |
| _On Axis End ()_ | Activates when the axis becomes zero. |
| _On Axis Active ()_ | Activates every frame while the axis is non-zero. |