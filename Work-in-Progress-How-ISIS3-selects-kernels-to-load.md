ISIS selects the SPICE kernels to be used with an ISIS cube as part of running the spiceinit application.

The user can enter kernels they would like to load via spiceinit (either by hand, or with a parameter file) or use the spice server, but that is not covered by this write up. This write up covers what happens when spiceinit selects kernels from the default location (`$ISIS3DATA/mission/kernels`) using the ISIS3 kernel databases. 

In spiceinit, the KernelDb class is used to select which kernels to load. This class could be called directly to query the ISIS3 kernel databases, if this is something that we end up wanting to do. 

First the allowed kernel “types” are specified for both cks and spks: nadir, predicted, reconstructed, and smithed. Here, these are in order of least to most accurate. For more information about these kernel quality categories, please see: https://isis.astrogeology.usgs.gov/Application/presentation/Tabbed/spiceinit/spiceinit.html

The correct kernel database file to load is determined using the mission name and the cube’s label (to get the instrument ID.) 

The most recent kernels.db file in the appropriate directory is used (unless there is a kernels.conf file -- see below) 


From an infrastructure perspective (probably not relevant here, but there are some obvious questions that the above brings up and these may help to answer some of them): 

In the ISIS3 data area, shell scripts within each ck and spk directory that receive new kernels from an automated download script are run to re-generate kernel database files when new kernels are downloaded. These scripts are usually named `makedb` and call the ISIS3 application makedb. After update, in most cases, these new kernels and kernel database files are immediately pushed to the rsync server. 
