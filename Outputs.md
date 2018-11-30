# Outputs from OpenHAM

## Output file formats

### Scalar outputs

Scalar outputs are written in a file in tab-separated-value (tsv/csv) format:

First line contains description of quantities and units in brackets, for example:
~~~
Time [d]<tab>T_left [C]<tab>RH_left [%]
~~~

`<tab>` is the tab character.
The following lines contain output values for each output time point, the values are written in english locale and separated by tab characters.

This file can be directly copyied into Excel/LibreOffice etc. and also directly used in the free post-processing software [PostProc 2](http://www.bauklimatik-dresden.de/postproc).

### Fields/Profile outputs

`d6o`-containers are used, see DataIO reference docs.

## Output files
The following output files are created automatically from OpenHAM.

### Surface values

* surface temperatures left and right
* surface relative humidities left and right
* surface vapor pressures left and right
* total heat and enthalpy fluxes left and right

Written into file `SurfaceValues.tsv`.

### Moisture mass integral

* integral moisture mass of entire grid

Written into file `Integrals.tsv`

### Layer-specific outputs

* temperatures, humidities, vapor pressures at left and right side of layer
* integral moisture mass of layer

Written to files `Layer_xxx.tsv`, where `xxx` is the material layer index from left to right.

### Profiles

For profiles, the DATAIO file format is used.

* temperature profile `T_profile.d6o`
* relative humidity profile `rh_profile.d6o`
* moisture mass profile `mwv_profile.d6o`
* vapor pressure profile `pv_profile.d6o`

## Post-Processing
Output files are best analysed with the free post-processing software [PostProc 2](http://www.bauklimatik-dresden.de/postproc).
