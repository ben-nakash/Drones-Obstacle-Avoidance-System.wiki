We want the drone be able to perform tasks that usually being carried out by a person, and let that person continue doing other things at that same time (Or allowing that person to complete tasks that he alone cannot perform).

For example, a farmer need to go out to his fields and inspect his crops every day - a chore that alone takes a very long time to perform. That's why we want to drone to inspect the crops by himself and without any assistance or guidance, so in that time the farmer would be able to do other things he has to do.  
Another example is when a person go out for extreme sports and wants to film himself. That person cannot film himself and it requires another person to follow him the take the video.


#### **This is why our project is divided to two problems we want to solve:**
**1.** Improving the autonomous flying capabilities of the drone by identifying obstacles using sensors and avoiding them automatically.  

**2.** Conducting an exchange between two different drones by synchronizing information in order to avoid a collision (Through the exchange we'll have two different drones going to the same coordinates, therefore there is a collision hazard).

***

## Demands

Looking from a user perspective, our demands from our drone and software are:  
##### Obstacles Detection & Avoidance
1. We want that there would be no need to re-calibrate the drone every time it has an obstacle in his path.
2. The drone would know how to avoid obstacles in a good and efficient way while keep filming and following his target.

##### Drones Replacement
1. The exchange would be as fast as possible for two reasons:  
   * To minimize battery consumption.
   * To maintain a continuous filming of the target without any information loss. 
2. The exchange would be efficient and safe, and won't require a too big area.
3. The exchange would happen way above ground so there won't be any chance of hitting another person by accident.

***

## The Problem in terms of Software Engineering 

In this project we will work with a flight controller of type 'Pixhawk'. This controller is based on an open source environment, and we will likely to program in C and C++ languages.  
There are a few software issues that we need to solve in this project:

**1. Reading data** from the distance sensors in real-time in order to detect obstacles in the drones path. These sensors would be assembled upon the drone, and be connected to the Pixhawk controller.  

**2. Avoid colliding with an obstacle that has been discovered in the drones path:**  
we will have to develop a software that would be able to navigate the drone to a safe route in a way that it won't tha same obstacle or another one that may be in his escape route.
There are already a few obstacle detection algorithms in the market, but they use advanced and expensive technology that is not within our budget limit. And so, we need to develop and modify such algorithm to allow good obstacle detection while fitting our limited budget and hardware.

**3. Drones Synchronization:**  
When a drone detects that his battery getting low he would send a replacement request to the cloud server. Our job is to develop a software that would synchronize information so the the replacement would be:
   * **Fast:** In order to save as much battery power as we can.
   * **Efficient:** Both for saving battery power and so that the replacement won't require too big area.
   * **Continuous:** The drone's goal is to film a person while skiing, so we want that the replacement would be smooth, and we won't lose information in between.