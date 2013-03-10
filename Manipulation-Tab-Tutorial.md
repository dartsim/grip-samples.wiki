The manipulationTab example shows how to test any implemented manipulation technique in the DART environment. Currently, a basic Jacobian-based grasping algorithm has been implemented with the latest _huboplus_ model. It is designed to only work with the following two world files: _manipulationTab_World.urdf_ and _manipulationTab_World_wheel.urdf_.

***
### Steps

1. Build and run the _**manipulationTab**_ application. 

2. Load one of the two specified world files located in the _**scenes**_ folder by choosing **File | Load** from the menu or clicking the **Load** button in the tool bar.

3. Click on _**Manipulation**_ on the bottom of the GRIP interface to see the custom interface created for this example app. It has 6 buttons and a check box option.

4. Click _**Set Predef Start**_ to set the predefined start configuration for the grasping problem. This will set the robot's right arm to a predefined configuration. To set a custom start configuration, move to the Inspector tab and change the robot's joint values to the desired values. Then, click on **_Set Custom Start_** to store such configuration.

5. Click _**Show Start Conf**_ to see stored start configuration.

6. Click the target object in the world's tree view to the right of the interface. Note that every time a different object is clicked, such object is set as the target object to be grasped. _**DO NOT SELECT ground OR table AS TARGET OBJECTS**_

7. Click _**Plan Grasping**_ to start the _offline_ grasping process. The robot's arm will be moved to the calculated grasping point via an inverse Jacobian. Once there, the hand will be closed until most of the links are in collision with the target object. The robot will move the grasped object to different locations and it will open its hand at the end in order to drop the object.

8. Once the planner returns - should take less than 3 secs-, you can click the **_Play_** button located in the top part of the interface to start the dynamic simulation.

***

### General Notes
* Before starting the simulation, you can click the check box **_Show Grasp Markers_** to show the computed grasping point in the target object.

* To test the manipulation technique on different target objects, open the **_manipulationTab_World.urdf_** in a text editor. Uncomment any of the included urdf models. Please only limit the number of objects to grasp to 1 as the inverse Jacobian does not check for collisions in the motion path.

* The file **_manipulationTab_World_wheel.urdf_** contains a model of a car's driving wheel. The robot will try to grab and pull such wheel in order to make it spin. For this world, select either the **handle** or **base** nodes in the tree view as the target object.

* You will be able to see the Grasp markers only after pressing Plan Grasping-and clicking on the check-box-, as this call will calculate such markers.

* Feel free to explore the source code for implementation details. 
