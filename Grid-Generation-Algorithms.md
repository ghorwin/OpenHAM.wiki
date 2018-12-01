**OpenHAM** implements different options for handling numerical grids:

1. use pre-defined grid from project file
2. generate equi-distant grid (default)
3. generate a variably-spaced grid

## Pre-defined grid

Pass the command line flag `--no-disc` and the grid is used as defined in the project file. This allows using a reference grid or a grid that was generated with some suitable preprozessor (python script, DELPHIN user interface, ...)

This is a useful option for comparisons between simulation models, where differences related to the grid shall be excluded.

## Equi-distant grids

Pass the command line argument `--disc=equi:<>` to specify this, where _dx_ is the element width. By default, an element width of 0.001 m is used.

Each material layer defined in the project is split into equal sizes grid cells, whereby the given element width _dx_ is used to compute the number of elements _n_. Since it is possible that _n_*_dx_ is not equal to the material layer width, the actual grid cell width is recomputed from _dx_ = _layer width_/_n_

Hence, unless each layer widths can be divided by the given _dx_ without remainder, the actual _dx_ value will differ in each material layer.
