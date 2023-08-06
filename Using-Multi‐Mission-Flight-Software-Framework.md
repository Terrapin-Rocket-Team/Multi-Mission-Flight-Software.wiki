# Using Multi-Mission Flight Software Framework

This section provides a step-by-step guide on how to effectively implement the Multi-Mission Flight Software Framework. At a high level, the implementation process involves the following key steps:

1. Create a Child Class: Begin by creating a child class of the state class. This class will serve as the foundation for your specific mission implementation, allowing you to extend and customize its functionality.

1. Sensor Initialization: Next, initialize the sensors that your mission requires. Depending on the specific sensors needed (e.g., Barometers, IMUs, GPS modules), ensure they are properly set up and configured.

1. Attach Sensors to Child Class: Once the sensors are initialized, you need to attach them to your child class. This step establishes the connection between your mission-specific logic and the data gathered from the sensors.

While reading this page reference this [example folder](https://github.com/Terrapin-Rocket-Team/Multi-Mission-Flight-Software/tree/main/Examples/Basic_Example) for an example implementation of what will be described. 

## Creating State

In order to utilize this library to its full ability, you must create 3 initial files within the mission specific folder. The folder tree should look like this:
* {Mission Name}
  * {Mission Name}.ino
  * {Mission Name}State.h
  * {Mission Name}State.cpp

For an example implementation of these files see the example folder linked above.

## Creating Sensors

In order to create sensor type objects in your main script you must first check that your sensor type and specific sensor is supported.
* All supported sensor types have a folder [here](https://github.com/Terrapin-Rocket-Team/Multi-Mission-Flight-Software/tree/main/Sensors)
* All supported sensors for a specific type are listed at the top of the class definition for that specific sensor type: see Multi-Mission-Flight-Software/Sensors/{Sensor Type}/{Sensor Type}.h

If you specific sensor and it's sensor type are supported you can implement it's use as follows (reference Barometer in [Basic_Example.ino](https://github.com/Terrapin-Rocket-Team/Multi-Mission-Flight-Software/blob/main/Examples/Basic_Example/Basic_Example.ino))
* Initialization: {Sensor Type} {Variable Name}("{Sensor Name}");
* Addition to state: {State Name}.add{Sensor Type}({Variable Name});
* Setup: {State Name}.state{Sensor Type}.setup{Sensor Type}();
* Read Data: {State Name}.state{Sensor Type}.read{Sensor Type}();