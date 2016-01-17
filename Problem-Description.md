We want the drone be able to perform tasks that usually being carried out by a person, and let that person continue doing other things at that same time (Or allowing that person to complete tasks that he alone cannot perform).

For example, a farmer need to go out to his fields and inspect his crops every day - a chore that alone takes a very long time to perform. That's why we want to drone to inspect the crops by himself and without any assistance or guidance, so in that time the farmer would be able to do other things he has to do.  
Another example is when a person go out for extreme sports and wants to film himself. That person cannot film himself and it requires another person to follow him the take the video.


#### **So my project's main goal is:**
Improving the autonomous flying capabilities of the drone by identifying obstacles using sensors and avoiding them automatically.  

***

## Demands

Looking from a user perspective, our demands from our drone and software are:  
##### Obstacles Detection & Avoidance
1. There would be no need to re-calibrate the drone every time it has an obstacle in his path.
2. The drone would be able to detect obstacles in his path using sensors.
3. The drone would avoid the detected obstacles using an algorithm I'll develop.

***

## The Problem in terms of Software Engineering 

In this project I'll work with a flight controller of type 'Pixhawk'. This controller is based on an open source environment, so I'll probably program in C and C++ languages.  
There are a few software issues that I need to solve in this project:

**1. Reading data** from the distance sensors in real-time in order to detect obstacles in the drones path. These sensors would be assembled upon the drone, and be connected to the Pixhawk controller.  

**Update 17/01/16:** The sensors would be connected to an Intel Edison processor that lies on an arduino board.

**2. Avoid colliding with an obstacle that has been discovered in the drones path:**  
I'll have to develop a software that would be able to navigate the drone to a safe route in a way.
There are already a few obstacle detection algorithms in the market, but they use advanced and expensive technology that is not within our budget limit. And so, I need to develop and modify such algorithm to allow good obstacle detection while fitting to our limited budget and hardware.