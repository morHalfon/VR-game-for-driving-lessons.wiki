This page is to help understand the folders and files in the project.

## DrivingLessons folder:
This is the main folder and contains the entire project.
### Assets folder: 
contains all the scripts and graphics.
1. Scripts folder contains all the scripts of the automatic traffic vehicles and traffic lights.<br/>
path to folder: DrivingLessons\Assets\scripts
* Camera turn - controls the movement of the VR with the display.
* CarsStarter - locates all the cars in random points in the city.
* ControlCar - controls the automatic traffic vehicles. The script controls their speed,
their path and deals with collisions with other vehicles.
* CrossJunction - alerts when the user's car passing a red light.
* EditorPath - draws the different paths for the automatic traffic vehicles.
* JunctionEditor - contains all the junctions paths. Choose randomly the next path of the automatic
traffic vehicles when arriving a junction.
* PathsEditor - contains all the paths without junctions. Choose randomly the next path of the automatic
traffic vehicles when exiting a junction.
* StopLightsController - script that sets the traffic lights for the first time in the simulation.
* TrafficLightController - script that switches the lights in the traffic lights.
2. User car scripts folder.<br/>
path to folder: DrivingLessons\Assets\Standard Assets\Vehicles\Car\Scripts
* Blinking - sets the user's blinking option with sound and alerts.
* CarController - controls the user's car. Moves the car according to wheel's angle, sets speed according <br/>
to pedals and find the violations of the user.
* CarUserControl - gets the pedals input and pass it to CarController script.
* Pause - controls the screens of the simulation. 
* QueueMsg - script that creates a Queue of messages to the user and displays them.
3. Speedometer scripts folder.<br/>
path to folder: DrivingLessons\Assets\Standard Assets\Vehicles\Car\Scripts\_SpeedoMeterAssets\_Scripts
* PlayerScript - computes the user's car speed.
* SpeedoMeterScript - displays the user's car speed on the speedometer.