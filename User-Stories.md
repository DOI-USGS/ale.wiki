# User Stories
This page is a collection of user stories for the design of EAL. This library is being developed to interoperate with the ASC ISIS3 library, but the design is intentionally being considered external to the existing ISIS3 code base.

Additional user stories can be submitted through [issue #19](https://github.com/USGS-Astrogeology/eal/issues/19).


- [ ] I want to get the position of an object relative to another object at a given time so that I can parameterize a sensor model.
- [ ] I want to get the velocity of an object relative to another object at a given time so that I can parameterize a sensor model.
  - [ ] If velocity is not available from the raw data I want to be able to interpolate it.
- [ ] I want to get the rotation from one reference frame to another reference frame at a given time so that I can parameterize a sensor model.
- [ ] I want to get the angular velocity of one reference frame relative to another reference frame at a given time so that I can parameterize a sensor model.
- [ ] I want to maintain consistency for velocity interpolation between position and rotation so that __________.
- [ ] I want to be able to get my data from SPICE kernels.
- [ ] I want to be able to input position and pointing data points to interpolate over so that non-Spice data can be used.
- [ ] I want to be able to input position and pointing functions to evaluate so that I can perform exploratory analysis and perform a bundle adjustment.
- [ ] I want to be able to interpolate over a set of data points using various methods so that I can understand the impact of interpolation on the resultant solution.
  - [ ] Linear
  - [ ] Quadratic
  - [ ] Spline
  - [ ] Lagrange of degree n
- [ ] I want to be able to reduce a set of data points to a smaller set that interpolates the same within a given tolerance so that I can reduce total data volumes.
- [ ] I want to be able to read position and rotation data from the following file types:
  - [ ] SPICE kernels and PDS Image file
  - [ ] ISIS Cubes
  - [ ] USGS CSM ISDs
