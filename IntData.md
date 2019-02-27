The **IntData** component stores a single integer value, aka [int](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/int). An int is a number value that can be negative, but cannot have decimal places - also known as a whole number. If you want to allow decimal places, use a [[FloatData]] instead.

An IntData is commonly used to store score, lives, health, or other values which do not need decimal places.

This is a [[Data]] component, and includes both [[Action]] functions and [[Activator]] triggers. Actions, Activators, and Data make up the core system for the **Dino Unity Toolkit**.

*Image: An IntData component set up to work with a [[UITextAction]] to display the player's score. When the player collects a coin, it adds 10 to the IntData's value, which then changes the text.*

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Data/IntData.png)

*Image: The IntData from above in action.*

![](https://github.com/CodingDino/Dino-Unity-Toolkit/blob/master/Documentation/Data/IntData-Example.gif)

## Properties

### Settings

These settings set limits and conditions for the FloatData.

| Parameter:   | Description:  |
| :----------- | :------------ | 
| _Starting Value_ | The starting value for the IntData.  |
| _Has Min Value_ | Does the FloatData have a minimum value?  |
| _Min Value_ | The minimum value for the IntData - only used if Has Min Value is true. |
| _Has Max Value_ | Does the IntData have a maximum value?  |
| _Max Value_ | The maximum value for the IntData - only used if Has Max Value is true. |
| _Save ID_ | What ID should this value be saved under? This must be UNIQUE - any shared IDs will override eachother when saving. |

If Has Min Value is set to true, the current value of the IntData will not be allowed to fall below the minimum value, and if it reaches or exceeds that value, the On Value Min actions will be activated.

The same is true for Has Max Value - if the IntData's current value meets or exceeds the Max Value, it will be clamped to the Max Value and the On Value Max actions will be activated.

### Activation List

These are the lists of actions that will be activated when the above conditions are met

| Parameter:   | Description:  |
| :----------- | :------------ | 
| _On Value Change ()_ | Activates any time the current value is changed (different from previous value) |
| _On Value Max ()_ | Activates once when the current value changes to the maximum value |
| _On Value Min ()_ | Activates once when the current value changes to the minimum value |


## Actions

This component has several Action functions that can be triggered by Activators.

### ActionResetValue

This action sets the reset value to the starting value.

### ActionSetValue

This action sets the current value to the provided value. It will check if this new value is different from the old one and activate the On Value Change () actions if so. It will also check against minimum and maximum values, clamp the current value if necessary, and activate On Value Max () or On Value Min () actions as appropriate.

| Parameter:         | Description:  |
| :----------------- | :------------ | 
| _New Value_ | The new value that the data will be set to |


### ActionAddValue

This action adds the supplied value to the current data value, or subtracts if negative. It will check if the resulting value is different from the old one and activate the On Value Change () actions if so. It will also check against minimum and maximum values, clamp the current value if necessary, and activate On Value Max () or On Value Min () actions as appropriate.

| Parameter:         | Description:  |
| :----------------- | :------------ | 
| _To Add_ | This value will be added to the current data value. Use a negative number to subtract. |

### ActionSaveValue

This action saves the current data value to the player preferences, which can then preserve between scenes or be saved to disk. The Save ID must be set in the component's settings for this action to succeed - otherwise, an error will be printed.

### ActionLoadValue

This action loads a value saved previously in the player preferences and stores it in the current data value for this component. The Save ID must be set in the component's settings for this action to succeed - otherwise, an error will be printed.

### ActionClearSavedValue

This action clears the value saved previously in the player preferences. The Save ID must be set in the component's settings for this action to succeed - otherwise, an error will be printed.
