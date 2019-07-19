This document is a non-exhaustive collection of identified issues/concerns with the creation of a new ISD.

### Ephemeris Time
ALE pulls the ephemeris times from the image labels. This does not, however, take light time into consideration, and therefore does not make correction for it.

**Light Time Correction:** When an image is taken, the sensor takes note of the time. As the speed of light is not instantaneous, it takes time for the light from the surface of the target to reach the sensor. This means that the time that the sensor marks as the beginning of the image is actually a small time after the light reflected off of the surface, essentially taking an image of the target's past and misrepresenting it's position. ISIS takes light time correction into consideration when calculating more accurate times. USGSCSM, however, does not yet have this capacity built-in (and may never?). This will account for a minor delta in position calculations between the two sensor models.