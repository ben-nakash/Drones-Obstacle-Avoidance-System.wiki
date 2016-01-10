Today, getting a drone to a goal location is something we've all already seen. But when it comes to the situation when it also needs to detect and avoid obstacles on its path then we can see two fundamentally different "arbitration mechanisms":

**1.** Hard Switches – Winner takes all approach.
   * Go straight away from the obstacle disregarding the goal location.
   * If there's no obstacle in our path to our goal location then go there straight.

**2.**	Blending – Combined Behaviors.  
In this approach we combine the angle to the obstacle and the angle to the goal location to get a new desired angle. This way we can avoid the obstacle but in the same way keep going to our desired location.
*******************
Each of these approaches has its own advantages and disadvantages. So how can I decide which approach to go with?
To answer this question we need to consider the approaches in two different situations:

**a.** Performance.

**b.** Analysis.

The nice thing about the winner takes all approach is that if go to goal is only going to goal, then I can analyze that; and if obstacle avoidance is only avoiding obstacles then I can analyze that. This means that from an analysis point of view it's easier for me to deal with hard switches.

But if we look from the performance point of view, then the hard switches are less preferred and that because while avoiding the obstacle there is no consideration of its goal location. In this point of view we prefer the combined behavior, since there we consider our goal location combined with the obstacle location in order to calculate a new path.
But in approach we're not necessarily going to goal, and not necessarily avoiding obstacles, so this method is harder to analyze.

At the moment, I believe that the combined behavior is the best approach to go with our drone. But it might change in further research.

You can find a basic algorithm for obstacle avoidance (first sketch) by clicking ![this](https://github.com/ben-nakash/Drones-Obstacle-Avoidance-System/blob/master/Basic%20Obstacle%20Avoidance%20Algorithm.txt)