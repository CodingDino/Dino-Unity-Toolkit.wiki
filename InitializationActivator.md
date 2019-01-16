The **InitializationActivator** component triggers an action when Unity's initialization functions are called. See Unity's [Execution Order](https://docs.unity3d.com/Manual/ExecutionOrder.html) documentation for details about when each of these functions are called and in what order relative to other functions.

This is an [[Activator]] component, and does nothing on its own, instead triggering a linked [[Action]] component. Actions, Activators, and [[Data]] make up the core system for the **Fife College Drag 'n Drop Toolkit**.

*Image: An InitializationActivator set up to start a timer when the game starts.*

![](https://sarahmakesgames.files.wordpress.com/2019/01/initializationactivator-e1547660309563.png)


## Properties

### Activation List

These are the lists of actions that will be activated when the above conditions are met

| Property:   | Description:  |
| :----------- | :------------ | 
| _On Awake ()_ | Perform these actions once when the GameObject is first created. |
| _On Enable ()_ | Perform these actions every time this component or its GameObject are enabled. |
| _On Start ()_ | Perform these actions once when the GameObject is about to enter it's first Update loop. |