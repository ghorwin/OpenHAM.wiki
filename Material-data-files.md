DELPHIN 6 material data files are used as input, with the extension `.m6`. A format description of the file format is given in:


## Subset of material data used in OpenHAM

OpenHAM only supports a subset of the material data files and is not really flexible. The following data **must be present**:

Parameters:

- LAMBDA_DRY
- CET
- RHO

Functions:

- Ol(pC)
- Kv(Ol)
- Kl(Ol)

See also [Material modeling](material-modeling)