# Outputs from OpenHAM

## Output files
The following output files are created automatically from OpenHAM.

### Scalar values

* surface temperatures 
* surface relative humidities
* surface vapor pressures 
* total heat flux left and right

For each material layer:
* integral moisture mass

Scalar outputs are written in a file in tab-separated-value (tsv/csv) format:

First line containts description of quantities and units in brackets, for example:
~~~
Time [d]<tab>T_left [C]<tab>RH_left [%]
~~~

`<tab>` is the tab character.
The following lines contain output values for each output time point, the values are written in english locale and separated by tab characters.

This file can be directly copyied into Excel/LibreOffice etc. and also directly used in the free post-processing software [PostProc 2](http://www.bauklimatik-dresden.de/postproc).

### Profiles

For profiles, the DATAIO file format is used.

* temperature profile `T_profile.d6o`
* relative humidity profile `rh_profile.d6o`
* moisture mass profile `mwv_profile.d6o`
* vapor pressure profile `pv_profile.d6o`

## Post-Processing
Output files can be analysed with the IBK [PostProc 2](http://www.bauklimatik-dresden.de/postproc) software or by using the python scripts in `scripts` directory.
