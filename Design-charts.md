# Charts describing the project

Diagram 1: Represents the objects and scripts currently in the project. It describes the structure of the project.
- The objects in the project are: city, user's vehicle, automatic traffic vehicle, traffic-lights and street signs.
- In the diagram the objects are attached to scripts that controls their behavior.
- The objects are marked with red squares and the scripts are in the light-blue ellipses.

![Figure 1](https://github.com/morHalfon/VR-game-for-driving-lessons/blob/master/images/1.PNG)

Diagram 2: This is a diagram that describes an intersection from above. The intersection has 4 entrances, At each entry will have an invisible barrier that will serve as an indication of the use's car entering the intersection. With This indicator we can see where the user entered and where he exited. In addition there are traffic-lights that show identical lights in opposite directions of traffic. You can see some of the lanes that exist within the intersection and the options available to the vehicle.

![Figure 2](https://github.com/morHalfon/VR-game-for-driving-lessons/blob/master/images/Junction2.PNG)

Diagram 3: This is a state chart that describes what will happen in the simulation in specific situations.
The initial situation is "start the simulation" and then drive the vehicle. After every situation that happens in the simulation, such as arrival at the intersection, always returns to the initial state of driving the vehicle.
In any situation encountered when driving the simulation, when the response is normal we return to the situation
Of driving. When the response is incorrect, the diagram refers to the "Deal with violation" state in which we will handle the project in a message to the user, decreasing his score and more.

![Figure 3](https://github.com/morHalfon/VR-game-for-driving-lessons/blob/master/images/2.PNG)

Diagram 4: This is a state chart of the TrinusVR application that we use to broadcast the game from the computer to the cell phone. This chart describes the steps that must be taken to use the simulation application.

![Figure 4](https://github.com/morHalfon/VR-game-for-driving-lessons/blob/master/images/3.PNG)
