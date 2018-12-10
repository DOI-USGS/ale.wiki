# Project Goals
The Ephemeris Abstraction Library (EAL) aims to solve two problems when dealing with ephemerides:

## Data Format Abstraction
There are several different formats for storing ephemeris data. The most common is SPICE kernels, but this data is often accessed and then stored in a new format before calculations are done. These intermediate formats are opaque and confirming that everything is being properly converted between platforms can be laborious. Similar to how the GDAL project has solved this problem for image data formats, EAL hopes to solve this problem for ephemeris data formats.

The first targeted data formats are
* SPICE kernels
* ISIS cubes
* USGS CSM ISD meta-data files

We expect this list to grow as other data types are requested by the community.

## Data Interpolation and Fitting
Once ephemeris data is available to actually use it for calculations, users need to be able to interpolate over discrete data points. Often times, users will also want to fit functions over a data set and evaluate these functions. In C++, these operations involve various libraries such as GSL and Eigen, or even hand written code to perform different numerical calculations. EAL hopes to provide a single library that can be used to easily perform these calculations on ephemeris data using several different techniques that are chosen specifically for ephemeris data.

For interpolating positional data, the first targeted interpolation methods are:
* Piecewise linear
* Natural cubic spline
* Hermite cubic spline

For interpolating rotational data, the first targeted interpolation methods are:
* Piecewise linear quaternion interpolation
* Piecewise spherical quaternion interpolation
* Piecewise linear Euler angle interpolation
* Natural cubic spline interpolation

EAL will also support polynomial fitting and evaluation of positional data and Euler angles.

As with data formats, we expect these lists to change as the community requests support for new interpolation methods and functions.

## External Dependencies

- GNU Scientific Library - Why? What Are the consequences of having this library? What are the consequences of not having this library?
- Eigen - Is this a dependendency?
- Python - Why? As above.

