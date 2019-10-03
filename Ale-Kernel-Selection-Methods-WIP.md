## ALE Spice Root

### Kernel Downloads
This method uses metakernels that can be downloaded from: 

`https://naif.jpl.nasa.gov/pub/naif/pds/data/{mission}/{mission_sub_directory}/extras/mk/*`

So for MRO the mission is `mro-m-spice-6-v1.0` and the mission_sub_directory is `mrosp_1000` so the full URL for MRO is:

`https://naif.jpl.nasa.gov/pub/naif/pds/data/mro-m-spice-6-v1.0/mrosp_1000/extras/mk/*`

Metakernels contain string paths to kernels that are in the `data` directory located along side of the `extras` directory. These metakernels are parsed and the kernel paths are loaded into memory, more commonly referred to as furnishing kernels. So to use metakernels you will need both the `extras` directory and the `data` directory from the respective mission. The best way to do this is to download the entire directory under the respective mission. To get all of the necessary data for MRO you would download

`https://naif.jpl.nasa.gov/pub/naif/pds/data/mro-m-spice-6-v1.0/`

While this will contain more information than you absolutely need it's the structure that ALE is expecting.

### Spice Root Set
Once these kernels and metakernels are accessible, the `ALESPICEROOT` environment variable will need to be set which will be whatever directory your data is sitting in. (The data directory being something like `/Path/to/data/` where `mro-m-spice-6-v1.0` would be sitting under that path.)

For people internel to the USGS:

Add the following to your .bashrc:

`alias spicemount='sudo mount -t nfs -o resvport beegfs-mgt.wr.usgs.gov:/beegfs-scratch/spice /scratch/spice/'`

Then either source your .bashrc and run `spicemount` or open a new terminal and run `spicemount`. You may need to create the `/scratch/spice/` directory on your computer.

Once that is done you should be able to run `export ALESPICEROOT=/scratch/spice/` then be able to instantiate any driver that has a directory under `/scratch/spice/`.

For people external to the USGS:

You should only need to run `export ALESPICEROOT=/Path/to/data/` then be able to instantiate any driver that has a directory under `/Path/to/data/`

## Kernel List

Any driver can be instantiated through a list of kernels passed in through the a props argument in a driver. Example:

```
file = /Path/to/Label.lbl
kernels = [Some, list, of, kernels]

with MyNaifDriver(file, props={'kernels': kernels}) as driver:
    isd = to_isis(driver)
```

This allows numerous ways to generate some list of kernels to pass through to the driver.

### From ISIS Spiceinit'd Label
### Metakernel from ISIS spiceinit'd Label