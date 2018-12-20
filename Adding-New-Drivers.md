The overall goal of a driver is to convert some serialization format to an Ale compatible JSON string where an Ale compatible JSON string is a homogenized format for storing ephemeris data. 

# Design
The challenge inherent in working with so many different serialization formats comes from handling different file types (e.g. retrieving keys from a PVL label versus an XML label) and handling different file standards (e.g. retrieving keys from a PDS3 PVL label versus an ISIS3 PVL label) compounded by exceptional cases where a particular consumer of a standard had unique requirements which could not satisfied by the standard, so they mutate the standard or implement a combination of standards as a workaround (e.g. Messenger's MDIS camera has a temperature dependent focal length; if reading from a PDS3 label, focal plane temperature must be acquired from the label and function coefficients to derive focal length as a function of temperature is acquired from  NAIF SPICE kernels. The keys for focal length temperature and function coefficients are unique to MDIS labels and kernels). 

To address this problem, multiple classes are written to match each serialization standard with methods implementing the typical approach for accessing a particular key from a format (e.g. a class that reads keys from PDS3 labels, a class that reads from ISIS3 PVL labels etc.). These classes are predominately a collection of [Python properties](https://docs.python.org/3/library/functions.html#property) where each property implements how to access one key required by Ale and a base `Driver` class implements common function to transform the properties and there return values into a JSON string. The resulting JSON string is generated from the names of the properties and their return values as key-value maps (e.g. a property named `instrument_id` that returns the string `"LRO"` would be serialized in JSON as `"instrument_id":"LRO"`). 

For a list of Ale keys, see: https://github.com/USGS-Astrogeology/ale/blob/master/ale/drivers/keys.py

A particular instrument driver simply a class which combines these generic classes through subclassing. This is normally referred to as [mixins](https://stackoverflow.com/questions/533631/what-is-a-mixin-and-why-are-they-useful). The base classes described in the previous paragraph stand by themselves and are combined to create a concrete driver. If you write a driver for MDIS PDS3 labels, you would subclass `PDS3` and `Spice` since the required MDIS data is spread across a PDS3 label and Spice kernels. If the instrument requires a unique implementation for any particular property (like our MDIS focal length example in the first paragraph), you simply overwrite that property in your new class.

Typically, any particular driver for any particular instrument only needs to define:
 * `instrument_id`:  returns an instrument ID understood by the SPICE kernels, should also verify label belongs to the expected instrument, usually be checking `INSTRUMENT_ID` or some equivalent key in the label. 
 * `spacecraft_name`: Returns the spacecraft name understood by the SPICE kernels, for example `CASSINI`
 
> **REMEMBER** In exceptional cases, you will need to override properties from the base classes in cases where a particular instrument has unique ways to acquire otherwise common keys.

> **WARNING: Remember Your Method Resolution Order** When inheriting from a combination of classes, be aware of what methods you are inheriting. [Method resolution order](https://www.python.org/download/releases/2.3/mro/) (MRO) is important when inheriting from classes in cases where two or more of the parent classes define the same method. Otherwise you might end up with strange errors. The TLDR on Python MRO: Methods are prioritized right to left. So `class MdisPds3Driver(PDS3, Spice)` would override methods in the `Spice` class in favor of methods in `PDS3` in a case where the two have the same method defined.  

# Files and Spice Kernels 

Files are member variables which are loaded on `__init__`. The metakernal path is returned by the `metakernel` property which should be defined by all drivers using Spice kernels for data retrieval (i.e. if you subclass the `Spice` mixin). 

# Defining Required Keys

Every driver needs a set of required keys as defined by the static member variable `required_keys`. These can vary drastically from driver to driver. For convenience, keys needed by the Ale JSON format are grouped by categories here: https://github.com/USGS-Astrogeology/ale/blob/master/ale/drivers/keys.py. Most only need to combine these through a union (e.g. `required_keys = keys.base | keys.framer | keys.filter | keys.transverse_distortion` in the case of an framer that utilizes different filters and uses a transverse distortion model). Custom keys can be added or removed at will if necessary. 

> **WARNING** Make sure that for every key you are requiring, you have a matching property either inherited or manually defined in the driver. Otherwise you will get an error when generating a JSON string from the driver.  


# Conventions

All driver classes are put into `pfeffernusse/<name>_driver.py` where `<name>` is the desired name for the driver. **It's important the driver is defined in a module with a name suffixed with _driver, this is how we programmatically distinguish which drivers to use in instantiating a new ISD.** 

Other things to keep in mind: 
* When writing a new method in your driver to get label or spice metadata, make sure it isn't already defined in a base class. 
* Only overwrite mixin class method definitions if the instrument driver differs from the generic implementation. 
* If you need to access metadata from the files, try doing it through a method rather than getting directly from the label member variable or spice calls (especially if already defined in a base), this prevents redefinitions and inconsistent values in case of programmer error. 
* If there exists many unique parameters for your instrument driver, think about whether those methods should be factored out into it's own new base class. (e.g. if you're working with a new distortion model or sensor model that doesn't yet exist as a base class). 

Example LRO_LROC driver similar to one defined in `pfeffernusse/drivers/lro_driver.py`: 

```Python
from glob import glob
import os

import numpy as np
import pvl
import spiceypy as spice

from ale.util import get_metakernels
from ale.drivers.base import LineScanner, Spice, PDS3, Isis3
from ale.drivers import keys


class LrocSpice(Spice, LineScanner):
    required_keys = keys.base | keys.linescanner

    @property
    def metakernel(self):
        metakernels = get_metakernels(years=self.start_time.year, missions='lro', versions='latest')
        self._metakernel = metakernels['data'][0]['path']
        return self._metakernel

    @property
    def spacecraft_name(self):
        return "LRO"


class LroPds3Driver(PDS3, LrocSpice):
    @property
    def instrument_id(self):
        """
        Ignores Wide Angle for now
        """

        instrument = self.label.get("INSTRUMENT_ID")

        # should be left or right
        frame_id = self.label.get("FRAME_ID")

        if instrument == "LROC" and frame_id == "LEFT":
            return "LRO_LROCNACL"
        elif instrument == "LROC" and frame_id == "RIGHT":
            return "LRO_LROCNACR"

```

