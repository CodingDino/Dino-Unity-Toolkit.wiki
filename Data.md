An **Data** component is a type of component from the **Fife College Drag n Drop Toolkit**. Data components store information to activate or be used by actions. This data can also be saved and loaded, between scenes or even to the hard disk between play sessions.

For example, the [[TimerAction]] keeps track of its current time using a [[FloatData]] script. While the timer is running, the **TimerAction** updates the value of the **FloatData** each frame.

Data components act as both [[Actions|Action]] and [[Activators|Activator]]. When the values change or reach set minimum or maximum values, they act as **Activators**, informing any linked **Actions** of the change. Alternatively, other scripts can activate **Action** functions on the **Data** components to set or add to the data.