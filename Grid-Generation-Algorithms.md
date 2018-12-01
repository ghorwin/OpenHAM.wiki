**OpenHAM** implements different options for handling numerical grids:

1. use pre-defined grid from project file
2. generate equi-distant grid (default)
3. generate a variably-spaced grid

## Pre-defined grid

Pass the command line flag `--no-disc` and the grid is used as defined in the project file. This allows using a reference grid or a grid that was generated with some suitable preprozessor (python script, DELPHIN user interface, ...)

This is a useful option for comparisons between simulation models, where differences related to the grid shall be excluded.

