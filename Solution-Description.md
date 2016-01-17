## How the system is going to look like:
![](http://i1067.photobucket.com/albums/u425/Ben_Nakash/OOD_zpsgpbmtlwj.png)

####This diagram shows the general structure of the entire system, including our project, and it contains several parts:

**1. Pixhawk Controller**  
Pixhawk is an advanced autopilot system designed by the PX4 open-hardware project and manufactured by 3D Robotics. It features advanced processor and sensor technology from ST Microelectronics® and a NuttX real-time operating system, delivering outstanding performance, flexibility, and reliability for controlling any autonomous vehicle.
Through this system we will get the data from the sensors.

**2. Distance Sensors**  
The distance sensors would be assembled and connected to the drone in order to scan the area in front of the drone for obstacles. The measurements taken by the sensors would be analyzed by an algorithm we will develop and will be stored within the Pixhawk controller. In our project we decided to use Laser based sensors after taking into account several different factors, among them you can find our budget limit, range and weight.

**3. Obstacled Identifying & Avoidance Software**
A software we will develop and burn into the Pixhawk controller. The software would get its input from the distance sensors and send the controller movement orders to avoid the identified obstacles.

***

## Offered Solution Description
1. Connecting the sensors to the Pixhawk controller via I2C connector. Checking the sensors for proper functioning by moving objects in front of it and checking the received data.

2. Developing first algorithm to identify obstacles and understanding their location compared to the drone.

3. First simulations, running the algorithm and checking it with on screen prints.

4. Developing movement orders to the drone taking in mind its location compared the obstacle's location using the algorithm we developed earlier.

5. Conducting more simulations and tests. Checking the algorithm in real-time flight of the drone.

***

## Description of the tools and IDE's I might use
#### Mission Planner:
With this software we are able to perform several actions with our drone:
* Giving it coordinates and a mission using Google Maps.
* Download log files of a mission and analyze them.

#### Arduino Software(IDE):
We can use this IDE to get the data from our sensors and conducting experiments fairly easy. This will be used mainly at first when we start working with the sensors and until we acquire some experience. Later on we will move to programming the Pixhawk controller.

#### ArduPilotMega(APM):
Open source platform that give us control over autonomous drones. Using Eclipse we can edit the ArduPilot code to fit our own needs.

#### DroneKit-Python API:
DroneKit-Python allows developers to create apps that run on an onboard companion computer and communicate with the ArduPilot flight controller using a low-latency link. Onboard apps can significantly enhance the autopilot, adding greater intelligence to vehicle behaviour, and performing tasks that are computationally intensive or time-sensitive (for example, obstacle avoidance and path planning).

***