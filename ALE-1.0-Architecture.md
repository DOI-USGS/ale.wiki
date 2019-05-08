### For the 1.0 release of ALE, we are moving to a slightly different architecture for the Python module.

## Overall Structure

Drivers will be responsible for homogenizing the data and new formatting functions will format the data in a driver for a specific type of sensor model. In addition, the load and loads methods will intelligently select the driver to use instead of the current brute force approach.

## Example Usage

```
import ale, pvl, json

label = pvl.load('EW0031509051D.IMG`)

# Manually selecting a driver
with ale.MessengerDrivers.MDISSpicePDS3(label) as driver:
    usgscsm_isd = ale.to_usgscsm(driver)

# Using ale.loads
usgscsm_isd = ale.loads(label, format='usgscsm')

# Using ale.load
usgscsm_isd = ale.load('EW0031509051D.IMG`, format='usgscsm')

with open('EW0031509051D.json', 'w') as fh:
    json.dump(usgscsm_isd, fh)
```

## Drivers

The driver structure is remaining largely the same as before. There will be a single base Driver class that all of the drivers inherit from. There will also be various mix-ins for different data sources such as PDS3 labels, PDS4 labels, and SPICE kernels. Unlike before 1.0, the mix-in class hierarchy will be completely flat and the base Driver class will be an abstract base class. This way, the formatting functions can use the interface of the abstract base class regardless of the driver and we avoid multiple inheritance issues.

### The base Driver class

The abstract base class for all of the drivers is fittingly called Driver. It requires the following interface:

- Get the rotation between two frames for the time range of the image
- Get start and stop time for an image
- Get line and sample counts
- Get the sensor frame ID
- Get the target body frame ID
- Get the frame chain between two frames and the frame types for all returned frames
- Get sensor type
- Get sensor name
- Get sensor platform
- Get line scan rates
    - Three lists: Line starts, start time, scan rate
- Get sample summing
- Get line summing
- Get starting detector sample
- Get starting detector line
- Get ISIS NAIFKeywords
    - Return dictionary of keywords and values/lists of values
- Get sensor model version
- Get focal length
- Get the detector to focal plane transformations
- Get the target body radii
- Get the detector center
- Get the USGSCSM distortion model

Some of the mix-in classes require attributes, such as a label. To avoid concerns with which constructor gets called, the Driver class constructor will take a `props` argument that is a dictionary of attributes the mix-ins will require.