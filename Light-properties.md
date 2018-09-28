* Directional light  
No other properties than it's intensity and direction. Having the default intensity 1.0 may be too intense, consider setting the intensity to about 0.5.  
* Point lights  
The point light distance is controlled by attenuation factors which is interactively explained here: http://learnwebgl.brown37.net/09_lights/lights_attenuation.html  
* Spot lights  
Work the same way as a point light with it's attenuation factors. In addition to that one can choose an Inner and/or outer angle which can be explaned by this image:  ![](https://i.imgur.com/P1KWMpg.png)
* Area lights  
Also uses attenuation factors.  
Have an x and y dimension that defines the rectangle of the area light.  
Still has some issues. One being that it emits light at a 90 degree angle and shoots in both directions.  
Works best at close ranges to surfaces.