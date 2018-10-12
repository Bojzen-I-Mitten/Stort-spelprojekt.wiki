* Min, Max and End values
Particles have several values called **min** and **max**. The initial state of the particles will recieve a random value between **min** and **max**. Some properties also have a **end** property. All particles will converge on this end value over it's life time.

* Relationship between sphere radius and distance from point
The system is controlled by a point and a sphere. The direction the particles recieve is from the point towards a random point on the sphere. Increasing the **distancetospherecenter** so that the point lies outside the **radius** of the sphere, you will have a cone shape. If the point is inside the sphere, it will shoot outwards towards the spheres sides.

* Making particles go inwards
Checking **SpawnAtEdge** will, at the moment, cause the particles to spawn offseted from the center point with the **radius** distance of the sphere. Having a value of 0 in **DistanceFromSpehereCenter** makes particles spawn on the edge of the sphere. Setting the **speed **to something **negative** will make the particles go inwards towards the point.

* Example, radius and DistanceToSphereCenter

**Small radius and short distance**

![](https://imgur.com/YZRhxdi.png)

**Small radius and long distance**

![](https://imgur.com/5vCj3mC.png)

**Large radius and long distance**

![](https://imgur.com/GTrjQ8C.png)

**Large radius and short distance**

![](https://imgur.com/58eyepL.png)