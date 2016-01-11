In this page I'll describe all the tests I plan to do in the process of this project, why I make these tests and their results. 

***

## Phase One:
After connecting the Lidar-Lite v2 to the Edison arduino board I need to perform several tests for several reasons:

* To make sure that the sensor works properly.
* To check the accuracy of the sensor in order to ensure no large deviation.
* To Check the beam width so I would know the width of the scanned area at different distances.

### The Tests:
**1.** Perform short range measurements - check the sensor for proper functioning (just to see its working and not giving me false/incorrect values). 

**2.** Perform long range measurements - check the sensor for proper measuring in longer distances starting from 5 meters to 40 meters (the difference between each measurement would be 5 meters). In addition, in each of these tests I'll check that it doesn't have a too big deviation.

**3.** Measuring the beam width - Even though we talk about laser, on such large scale even a laser beam spreads a little bit. So I want to check how much the beam spreads in different distances in order to know how wide is the scanned area.

***