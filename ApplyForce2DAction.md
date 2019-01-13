The **ApplyForce2DAction** component adds a force to a [Rigidbody2D](https://docs.unity3d.com/Manual/class-Rigidbody2D.html) component attached to the same GameObject. The result is a "push" in the direction of the force - this might be used for jumping, throwing and item, hitting / breaking something, etc. When you attach this component, the **Rigidbody2D** will automatically be attached as well. You will not be able to remove the **Rigidbody2D** component while the **ApplyForce2DAction** is attached. 

This is an [[Action]] component, and therefore must be triggered by a separate [[Activator]] component. Actions and Activators make up the core system for the **Fife College Drag 'n Drop Toolkit**.

*Image: ApplyForce2DAction attached to a player. There are no parameters.*

![](https://sarahmakesgames.files.wordpress.com/2019/01/setvelocity2daction-e1547414130473.png)

*Image: ApplyForce2DAction attached to a square which applies a positive y force when a button is pressed using an [[InputButtonActivator]].*

![](https://sarahmakesgames.files.wordpress.com/2019/01/inputaxisactivatorvid.gif)

## Actions

This component has several Action functions that can be triggered by Activators.

### ActionApplyForce

This will apply a force to the RigidBody in both the x and y directions, using a vector.

| Parameter:       | Description:  |
| :--------------- | :------------ | 
| _Force To Apply_ | Both the x and y components of the force to be applied. |

### ActionApplyXForce

This will apply a force to the RigidBody in only the x direction.

| Parameter:         | Description:  |
| :----------------- | :------------ | 
| _X Force To Apply_ | The amount of force to be applied, in the x direction. |

### ActionApplyYForce

This will apply a force to the RigidBody in only the y direction.

| Parameter:         | Description:  |
| :----------------- | :------------ | 
| _Y Force To Apply_ | The amount of force to be applied, in the y direction. |




