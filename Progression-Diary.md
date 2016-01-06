***
## This page will be updated according to our progress in developing this project throughout the year and until it's finished.
***
### Update 02/01/16:
In this point I can already start seeing how the whole system would look like more or less. The Intel Edison processor sits on an Arduino board. This board would be connected to the both to the Pixhawk via its Telem2 connector and to the Lidar-Lite 2 sensor we've got. I'll get the sensors measurements via the arduino board, and put the obstacles avoidance algorithms within the Edison chip. There it would analyze there data from the sensor, and send flight commands to the Pixhawk in order to fix its course.

As I said in the previous update, I focused on arranging the working environment in order to be able to work with the Edison processor. So I've done several things:

**1.** **Updated the Edison firmware successfully to 'Ubilinux'.**
The Intel Edison processor runs full linux OS in it. The factory settings from Intel brought it to us with a unix version named 'Yocto'. This type of linux is not debian based, and therefore very hard to work with to people who's not very familiar with unix environment.
After some researched I found that there's another linux distribution called 'Ubilinux' that is actually dedicated to be burned into the Edison board. The difference between 'Ubilinux' and 'Yocto' is that 'Ubilinux' is debian based. This gives us much more freedom, since we can install packages using the simple command of 'apt-get install'.

**2.** **Connected the Edison to a local WiFi network.**
As I previously said, the Edison runs full linux OS and this is why this processor is so versatile. We're going to give the Pixhawk flight commands using software that would run on the Edison. This means that I need to install already existing software on the Edison, and in addition I need to insert it a few Git repositories for these programs to work with. In order to do so I had to connect the Edison to the WiFi network. I did that by adding the network's SSID & Password to the file '/etc/network/interfaces' using the nano text editor (Linux shell editor).

**3.** **Preparing the Edison-To-Pixhawk connector.**
At this point, I already installed all the needed packages and software upon the Edison. The next step is to connect the Edison to the Pixhawk and run a test script to check they're working appropriate.

The Pixhawk has two different connections we can work with - TELEM2 and SERIAL4. I prefer using the TELEM2 connector because if would use this one then we only need to change the definition of one parameter (in the SERIAL4 we would have to change several Mavlink commands, and it might cause some trouble since i'm still not too familiar with Mavlink).
The TELEM2 connection require a DF13-6 Pin connector. The best way to connect the Edison to the Pixhawk is by UART-to-UART. In this method we take advantage of the UART connector we already have on the arduino board that the Edison is fixed upon.
**PAY ATTENTION THAT THE UART CONNECTOR IN THE ARDUINO BOARD WORKS WITH 3.3V, OTHERWISE WE NEED TO ADD A VOLTAGE-SHIFTER ** 

****************************************
### Update 02/01/16:
It's been a little while since the last update so i'll sum it all up:

**1.** We purchased a Lidar-Lite 2 distance sensor, and working on connecting it to the Pixhawk. In order to connect it we need to weld a few capacitors and attach to it an I2C connector. Once we get that done we would check the sensor for proper functioning using the Mission Planner software.

**2.** After massive research and many attempts to try and re-program the Pixhawk firmware, we've been told that doing this is very hard and not recommended at all. Therefor, we try a different approach now. We know that the Pixhawk would be connected to an Intel Edison processor. We've been told that it would be much smarter and simpler (relatively) to program the linux based processor instead of the Pixhawk. So now I (Ben) focus on arranging the working environment for programming the Intel Edison processor, and searching for code examples.

****************************************
### Update 20/11/15:
This is the first update within the diary, so to sum up all that been done by now:

**1.** Researched for distance sensors. We found that only laser based sensors can handle the distances we deal with (aprox. 40m). For now, we ordered a LIDAR-Lite 2 sensor ([link to sensor page](http://www.robotshop.com/en/lidar-lite-2-laser-rangefinder-pulsedlight.html) and we will start working with it. When we'll start getting results and see how we progress we may order a few more to create a more accurate obstacle detection.

**2.** Finalizing our Project offering document including the main problem, how we're going to solve it and some technical information about that, risks management and more that is needed for it.

**3.** Several meetings with Airscort crew. In those meetups we defined exactly what we want to develop, and some basics of how we're going to do that. We decided that an average skier travel in about 43 Kph and according to it decided the exact range we need the sensors to detect.  
Another thing we've talked about is how and were to locate the sensors upon the drone, while taking into account that the sensors we use only look forward. Having these problems in mind we decided to try making a stand for the sensors that is controlled be a servo engine which is connected to the drone's gyro sensor in order to maintain the stand horizontal during the drone's flying.
***