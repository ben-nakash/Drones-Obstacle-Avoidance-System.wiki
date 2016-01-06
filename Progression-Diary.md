***
## This page will be updated according to our progress in developing this project throughout the year and until it's finished.
***

### Update 02/01/16:
It's been a little while since the last update so i'll sum it all up:

**1.** We purchased a Lidar-Lite 2 distance sensor, and working on connecting it to the Pixhawk. In order to connect it we need to weld a few capacitors and attach to it an I2C connector. Once we get that done we would check the sensor for proper functioning using the Mission Planner software.

**2.** After massive research and many attempts to try and re-program the Pixhawk firmware, we've been told that doing this is very hard and not recommendable at all. Therefor, we try a different approach now. We know that the Pixhawk would be connected to an Intel Edison processor. We've been told that it would be much smarter and simpler (relatively) to program the linux based processor instead of the Pixhawk. So now I (Ben) focus on arranging the working environment for programming the Intel Edison processor, and searching for code examples.

****************************************
### Update 20/11/15:
This is the first update within the diary, so to sum up all that been done by now:

**1.** Researched for distance sensors. We found that only laser based sensors can handle the distances we deal with (aprox. 40m). For now, we ordered a LIDAR-Lite 2 sensor ([link to sensor page](http://www.robotshop.com/en/lidar-lite-2-laser-rangefinder-pulsedlight.html) and we will start working with it. When we'll start getting results and see how we progress we may order a few more to create a more accurate obstacle detection.

**2.** Finalizing our Project offering document including the main problem, how we're going to solve it and some technical information about that, risks management and more that is needed for it.

**3.** Several meetings with Airscort crew. In those meetups we defined exactly what we want to develop, and some basics of how we're going to do that. We decided that an average skier travel in about 43 Kph and according to it decided the exact range we need the sensors to detect.  
Another thing we've talked about is how and were to locate the sensors upon the drone, while taking into account that the sensors we use only look forward. Having these problems in mind we decided to try making a stand for the sensors that is controlled be a servo engine which is connected to the drone's gyro sensor in order to maintain the stand horizontal during the drone's flying.
***