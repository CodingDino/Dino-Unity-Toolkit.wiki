The **SpawnObjectAction** component creates a copy of a [GameObject](https://docs.unity3d.com/Manual/class-GameObject.html).

This is an [[Action]] component, and therefore must be triggered by a separate [[Activator]] component. Actions and Activators make up the core system for the **Fife College Drag 'n Drop Toolkit**.

*Image: SpawnObjectAction attached to a GameObject.*

![](https://sarahmakesgames.files.wordpress.com/2019/01/spawn-e1547658348413.png)

*Image: SpawnObjectAction creating copies of the green square every 1 second, using a [[TimerAction]]  component.*

![](https://sarahmakesgames.files.wordpress.com/2019/01/spawnvid.gif)

## Actions

This component has several Action functions that can be triggered by Activators.

### ActionSpawnObject

This action creates a duplicate (clone) of the provided GameObject. It places the new clone at the position and rotation of the SpawnObjectAction's GameObject.

| Parameter:         | Description:  |
| :----------------- | :------------ | 
| _To Spawn_ | The original object that will be cloned. |

