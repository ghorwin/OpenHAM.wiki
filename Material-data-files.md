DELPHIN 6 material data files are used as input, with the extension `.m6`. A format description of the file format is given in:


## Subset of material data used in OpenHAM

OpenHAM only supports a subset of the material data files and is not really flexible. The following data **must be present**:

Parameters:

- LAMBDA_DRY
- CET
- RHO

Functions:

- Ol(pC)
- lgKl(Ol)
- lgKv(Ol) or parameter MEW

See also description of the [material model](material-model).