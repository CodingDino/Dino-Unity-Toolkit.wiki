The **DecomissionActivator** component triggers an action when Unity's decomission functions are called. See Unity's [Execution Order](https://docs.unity3d.com/Manual/ExecutionOrder.html) documentation for details about when each of these functions are called and in what order relative to other functions.

This is an [[Activator]] component, and does nothing on its own, instead triggering a linked [[Action]] component. Actions, Activators, and [[Data]] make up the core system for the **Dino Unity Toolkit**.

*Image: An empty DecomissionActivator.*

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Activators/DecomissionActivator.png)


## Properties

### Activation Lists

These are the lists of actions that will be activated.

| Property:   | Description:  |
| :----------- | :------------ | 
| _On Application Quit ()_ | Perform these actions when the game is about to close. Note this will not be performed in the case of a game crash. |
| _On Disable ()_ | Perform these actions when the GameObject or component is being disabled. |
| _On Start ()_ | Perform these actions when the GameObject or component are being destroyed (deleted) from the scene. |