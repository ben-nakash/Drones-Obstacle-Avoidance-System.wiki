## Demands for our project

| **#** | **Description** |
|:---------|:---------|
| **1** | **Sensors Research:**  <br> 1. Which types of distance sensors there are in the market. <br> 2. Pros and Cons of each type of the sensors. <br> 3. Decide which type best fits to our requirements which consist weight, power consumption, price and range.|
| **2** | **Develop algorithm for obstacles identifying:** <br> 1. Getting the data from the sensors through the Pixhawk controller. <br> 2. Analyzing the data and give flight instructions to avoid a detected obstacle.|
| **3** |  **Develop algorithm for obstacles avoidance:** <br> 1. Test for getting an obstacle warning. <br> 2. Develop several methods to avoid the obstacle (Go right/left/above depends on the circumstances) <br> 3. Check for an alternative route and change flight course. |
| **4** | **Develop algorithm for Drones replacement:** <br> 1. Check battery status. <br> 2. Check distance from closest base. <br> 3. Predict expected battery consumption until replacement arrival and for getting back to base. <br> 4. Send a replacement request to the cloud server when low battery detected. <br> 5. Receive and handle replacement request from server. <br> 6. Conducting the replacement by moving the first drone few meters above until the secondary drone arrives in order to let it get into position and avoid collision hazard. |
| **5** | **Live testing and conducting experiments throughout the entire development:** <br> 1. Check sensors for proper measurements and functioning. <br> 2. Check the obstacles detection algorithm. <br> 3. Check the obstacles avoidance algorithm. <br> 4. Full real-time experiment with the drone for proper obstacle avoidance. <br> 5. Check the drones replacement algorithm by giving virtual coordinates and print the location data on the screen all the time until the replacement is complete. <br> 6. Full real-time experiment for drones exchange. |

***

## Risks Table
| **#** | **Risk** | **Risk Severity** | **Possible Solution** |
|:---------|:---------|:---------|:---------|
|**1**| Failure to comply in schedule | 5/5 | Put more hours to work.|
|**2**| Dependancy in a parallel team | 3/5 | Synchronization, Meetups and match expectations.|
|**3**| Unavailability of the drone for simulation | 2/5 | Talk about drone real time experiments long enough in advance.|
|**4**| Sensors connector doesn't fit to the Pixhawk connector | 2/5 | Research about the sensors in advance, it's connectors type and operation method. |
|**5**| Difficulty in adding the sensors to the simulation software | 4/5 | Reading and learning the simulation software. Watch other codes in github for how to work with Arduino. Asking for help from other team members that have more experience with the software. |
|**6**| Lack of knowledge in the drone's emulator and working environments (IDE's) | 2/5 | Learning the IDE's and the emulator |
|**7**| Inefficient programming that may cause overload on the processor and communication channels and increase battery consumption | 5/5 | Analyzing the efficiency of the written code and avoid unnecessary data processing. |
|**8**| Lack of knowledge about the Pixhawk controller and its way of work with the drone | 4/5 | Learning the commands that Pixhawk controls the drone with, how they're passed to the hardware and the way they work |
|**9**| Delay in developing the cloud server and receiving the information from it | 4/5 | Dependency in another team. We can give our own coordinates instead for conducting the experiments. | 
|**10**| Severe damage to the drone | 3/5 | Conducting simulations and experiments before getting to real-time experiments with the drone |
|**11**| Working overlaps in staff | 2/5 | Give each one of us different defined tasks for more efficient work within the crew |
|**12**| Sensors arrival is delayed | 4/5 | Writing the code using other much more simpler sensors and adjusting the algorithm when receiving them. |
|**13**| Edison & Pixhawk not cooperating | 3/5 | Checking the cable, consult with other people, further research. |