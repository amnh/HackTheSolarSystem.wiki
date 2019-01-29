> #### Create Software Tools That Help Us Understand Jupiter's Atmospheric Flow.

## Background

The planet Jupiter is one of the gas giants in our solar system, a planet which may have no solid core whatsoever. It is the fifth planet from the Sun, and orbits about 778 million kilometers or 5.2 Astronomical Units (AU) from it (Earth is one AU from the Sun). Jupiter's familiar stripes and swirls are cold, windy clouds of ammonia and water, floating in an atmosphere comprised mostly of hydrogen and helium. It spins much faster than the Earth, with a rotational period of about 10 hours; and with a tilted axis of a mere 5 degrees, it spins nearly upright and thus has no seasons the way Earth and other planets do.

Jupiter's appearance is a tapestry of colorful cloud bands and spots. The gas planet likely has three distinct cloud layers in its "skies" that, taken together, span about 44 miles (71 kilometers). The top cloud is probably made of ammonia ice, while the middle layer is likely made of ammonium hydrosulfide crystals. The innermost layer may be made of water ice and vapor.

The vivid colors you see in thick bands across Jupiter may be plumes of sulfur and phosphorus-containing gases rising from the planet's warmer interior. Jupiter's fast rotation—spinning once every 10 hours—creates strong jet streams, separating its clouds into dark belts and bright zones across long stretches.

With no solid surface to slow them down, Jupiter's spots can persist for many years. Stormy Jupiter is swept by over a dozen prevailing winds, some reaching up to 335 miles per hour (539 kilometers per hour) at the equator. The Great Red Spot, a swirling oval of clouds twice as wide as Earth, has been observed on the giant planet for more than 300 years. More recently, three smaller ovals merged to form the Little Red Spot, about half the size of its larger cousin. Scientists do not yet know if these ovals and planet-circling bands are shallow or deeply rooted to the interior.

In today's day and age, there are so many images available of Jupiter. Most recently, NASA's Space Probe Juno was able to take fascinating images of its continuously changing gas features. These features are often times storms which take the form of an eddy (Jupiter's iconic Great Red Spot is a giant storm bigger than Earth that has raged for hundreds of years). Eddies on Earth, which are associated with water currents, have been continuously studied and much is known about their movements and qualities. However, the eddies appearing on Jupiter are much more unfamiliar and mysterious.

From what satellites and probes have been able to capture, Jupiter's storm-like eddies are extremely violent, and have very fast translational and rotational speeds. Additionally, the different eddies form close to each other and they are often times very long lasting. Studying the eddies has posed quite an issue because spacecrafts and satellites are not always able to send images of the same eddies over short intervals of time. However there are so many remote sensing images available of the various eddies that we hope that by using some great new and innovative technologies we may be able to analyze the storms and determine their next moves.

---
## Solutions
1. Eddy statistics tool measuring important data (e.g. translational speed, rotational speed, radius, lifetime, etc).
2. Eddy prognosticator tool predicting/simulating the path of an eddy.
---
[Simulations of Planetary Climates with ROCKE-3D at NASA GISS](https://data.giss.nasa.gov/rocke3d/maps/)

We should find usable data, from the topography the planet (I do not know if that is available) 

The topography of Mars is incredible, even though the planet is less than half the size of Earth. The north's topography has been shaped by lava flows that have made the surface smooth, and the south is mountainous with many impact craters, some enormous.

[Cool flyover of Mars with false color to represent elevations](http://svs.gsfc.nasa.gov/1335)

Maybe for one part of the challenge, hackers would be posed to translate this topography map to the computer, and create a model simulating how water would disperse if all of the H2O was released from the polar caps?

[Contact, developer, and visualization developers of Mars' topography dataset](https://sos.noaa.gov/datasets/mars-topography/)

Also - this model seems reliable with over 600 million measurements. [MOLA DEM mosaic global v1](https://astrogeology.usgs.gov/search/details/Mars/GlobalSurveyor/MOLA/Mars_MGS_MOLA_DEM_mosaic_global_463m/cub)
[MOLA DEM mosaic global v2](https://astrogeology.usgs.gov/search/map/Mars/Topography/HRSC_MOLA_Blend/Mars_HRSC_MOLA_BlendDEM_Global_200mp_v2)

Data of one of the chemical/climatic variables you mention, the pressure of mars is currently 1% of Earth's, according to NASA. The polar caps, minerals, and soil could all provide sources of CO² and water to thicken the atmosphere (and thus increase the pressure) - however - processing all sources available on mars would only increase the pressure of about 7% of that on earth (nasa) which is far short of what is needed. therefore - we would need to be crafty with how to further increase pressure. We would need ~1 bar of pressure. (earth's is  1.013 bar)

[Inventory of CO² available for terraforming Mars](https://www.nature.com/articles/s41550-018-0529-6.epdf)

This paper finds that : 
 - if the whole volume of polar-cap CO² were placed into the atmosphere, it would increase the pressure to less than 15 mbar total
 - we take 12 mbar as the maximum plausible amount of CO² that could be released from carbonates
 - although possible, it is exceedingly difficult (and, in practice, impossible) to mobilize adsorbed CO2 in significant quantities.
 - One could imagine redirecting asteroids to hit Mars and release volatiles, but the global distribution of the gas that is present would require covering Mars with impact craters; again, this is not feasible in practice.
 - Although there is considerable uncertainty in an exact CO² pressure that could be produced, we will use 20 mbar as a representative maximum atmospheric pressure that could be achieved.

^ this refers to all of the available CO2 on Mars. (with the exception of the asteroid idea) So, we would still be in a deficit.

one method would be to spew out potent greenhouse gases with factories on mars. there is research being done of how to most efficiently do this - however it may be a nice idea to have people compute this data themselves (data is available for the potency of greenhouse gases) and figure out the necessary quantities of different gases to raise temperature/pressure to where we would like it to be. which leads us to.....

data of that variable on planet earth - chemicals of interest: ammonia, hydrocarbons, hydrogen, and fluorine compounds

A 2001 Caltech study, which called for the introduction of fluorine compounds, "indicated that sublimating the south polar CO² glaciers would require the introduction of approximately 39 million metric tons of CFCs into Mars’ atmosphere" 
"Photolysis would also begin to break down the CFCs the moment they were introduced, which would necessitate the additional of 170 kilotons every year to replenish the losses"

This is an in-depth article which focuses on five to seven fluorine compounds (while taking photolysis into account): https://www.pnas.org/content/pnas/98/5/2154.full.pdf

The unit of measurement for the potential of greenhouse gases is GWP: global warming potential. it is a measure of how much energy the emissions of 1 ton of a gas will absorb over a given period of time, relative to the emissions of 1 ton of carbon dioxide.

on the epa.gov site:
-CO², by definition, has a GWP of 1 regardless of the time period used, because it is the gas being used as the reference. O² remains in the climate system for a very long time: CO² emissions cause increases in atmospheric concentrations of CO² that will last thousands of years.
-Methane (CH4) is estimated to have a GWP of 28–36 over 100 years. CH4 emitted today lasts about a decade on average, which is much less time than CO². But CH4 also absorbs much more energy than CO². The net effect of the shorter lifetime and higher energy absorption is reflected in the GWP. 
-Nitrous Oxide (N2O) has a GWP 265–298 times that of CO² for a 100-year timescale. N2O emitted today remains in the atmosphere for more than 100 years, on average.
-Chlorofluorocarbons (CFCs), hydrofluorocarbons (HFCs), hydrochlorofluorocarbons (HCFCs), perfluorocarbons (PFCs), and sulfur hexafluoride (SF6) are sometimes called high-GWP gases because, for a given amount of mass, they trap substantially more heat than CO². (The GWPs for these gases can be in the thousands or tens of thousands.)  

![](https://github.com/amnh/HackTheSolarSystem/blob/master/images/img-1200.JPG)

_**Evolution of a dye cloud over a domain of (O)(100 x 100 m). Photo credit to Dr. Reniers and Dr Brouwer**_

One of the fundamental and unresolved questions in surfzone dynamics is how to predict the transport (spread + advection) of a patch of oil along the coast. The overarching goal here is to use machine learning and data mining approaches (eg artificial neural networks) to predict dispersion (spread) and advection estimates of pollutants in the surfzone.

---

## Solutions

1. * _**A "deep dream" oil spill generator.**_ Can we train a deep learning neural network using drone imagery to predict transport of oil spills? 

* _**Anything else you can think of!**_

---

## Resources

* [Resource link](http://hackthedinos.github.io/RC-pangea3/public/): A resource

---

> #### Challenge owner: [David Lindo](https://github.com/amnh/HackTheSolarSystem/wiki/David-Lindo)