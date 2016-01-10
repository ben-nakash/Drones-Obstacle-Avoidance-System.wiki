##Sensor Requirements

In order to determine which type of sensor I would like to use in this project I need to consider several aspects:

**1.** The speed of a skier.

**2.** The range that the sensor can work with.

**3.** Limitations of the sensor capabilities duo to its work principle.

**4.** Size & Weight of the sensor.

**5.** Price.
***

### Needed Operating Range
In order to calculate the needed range, I first need to know what is the speed of an average skier and an experienced skier. According to my research:
* **Average skier:** move in about 10-20 Mph which is about 4.5-9 meters per second.
* **Experienced skier:** move in about 40-60 Mph which is about 18-27 meters per second.

According to this, the maximum speed that the drone would fly would be 60 Mph, which is 27 meters per second. So for now, i'll demand a sensor with range of about 100-200 meters.

**Update 07/11/15:** After consulting with Yitzhak Tal & Itai Straus we've decided to go for a sensor that would be able to follow only an average skier since this would be only a prototype. The drone would fly in about 30 Kph which is 8 meters per second. Knowing this, I'll demand a sensor with range of approximatly 50-100 meter (would give the drone somewhere around 6-12 seconds to correct it's path and avoid collision).

**Update 10/11/15:** After further research and more consulting, we got to conclusion that an average skier would go ski around 43 Kph which is about 12 meters per second.

***

## Types of sensors, pros & cons

### Infrared Sensors (IR)
Infrared sensors are divided into several categories depending on their output. We are going to focus in the main 2 of them:

**1.** IR sensor with a binary output: This sensor only notify if he identified an object within its range, but its not capable of calculating the distance to it.

**2.** IR sensor with analog output: This sensor can also provide the distance to the identified obstacle.

#### Pros:
* Cheap.
* Small size & weight.
* Can determine the distance to the identified obstacle.

#### Cons:
* Can have difficulty to operate in a sunny environment (duo to the sun IR beams).
* Narrow scanning radius.
* Relative small range (60-810 cm).
* The color of the obstacle can impact on the measured distance.

***

### Ultrasonic Sensors
The work principle of ultrasonic sensors goes like this - it can identify objects from a distance by transmitting sound waves of high frequency for a short period of time. The sound waves encounter objects and return to the sensor as an echo. By calculating the time it took to receive the echo the sensor can determine how far the obstacle is.

#### Pros:
* Works on sound principle - therefore can be used regardless to lighting conditions.
* High accuracy, regardless to the color of the object.
* Wider scanning radius (comparing to the IR sensors).

#### Cons:
* Cost - more expensive.
* There may be measurement errors if we encounter a material that absorb sounds - which could be particularly problematic in a snowy environment.
* There may be measurement errors caused by weather.

***

### Laser Sensors
The operation principle of laser sensors goes like this:  It measures the distance to the object using a laser beam and able to calculate the distance to it by measuring the time it takes to the laser beam to reach the object and back.

The sensor accuracy is measured by the length of the laser beam and by the speed of the receiver which receives it.
a sensor with short pulse and fast receiver can be extremly accurate (to millimeters).

Despite that the laser beam is very narrow, when it spread for long distances the laser spot is expanding as a result of the divergence of the beam. Some effects of weather (as Sintiltzih) can also cause distortions and errors in measurement.

#### Pros:
* Very accurate
* Works for large distances
* Within our budget.

#### Cons:
* Very narrow scanning radius (direct laser beam).
* Can be very expensive - depends on the needed distance.

***

## Conclusions:
After this research and consulting with Yitzhak Tal & Itai Straus we decided to go for the laser sensors duo to reasons I've mentioned on top of this page.