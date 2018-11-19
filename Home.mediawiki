# OpenHAM Wiki

## Introduction

OpenHAM is an open-source Heat, Air and Moisture transport model, initially written by *Andreas Nicolai (andreas.nicolai -at- tu-dresden.de)*. It is meant as an **open source reference implementation** of the governing equations that are standardized, for example, in the HAMSTAD modeling document and the EN 15026 standard. It uses 1D geometries and includes an *automated grid generation* algorithm.

Also, it is a testing development to try out and demonstrate various solution methods for efficiently solving the coupled balance equations. 

OpenHAM is distributed under an open source license, so that the engine can be freely used and HAM solvers do not need to be black-boxes anylonger. Also, future master/PhD students won't have to spent too much time by redoing the same mistakes as many others before (such as myself) and wasting precious research time by writing and debugging basic solver code.

The code base is based on my PhD thesis (see reference below) and uses the standardized and documented data and output file formats of the commercial [[DELPHIN simulation software](http://bauklimatik-dresden.de)].

### Publications/References
- Nicolai A., _Modeling and Numerical Simulation of Salt Transport and Phase Transitions in Unsaturated Porous Building Materials_, PhD Thesis, Syracuse University, 2007
- Vogelsang S., Fechner H. & Nicolai A., _Delphin 6 Material File Specification_, Technical Report, Technische Universität Dresden, http://nbn-resolving.de/urn:nbn:de:bsz:14-qucosa-126274, 2013
- Vogelsang S. & Nicolai A., _Delphin 6 Output File Specification_, Technical Report, Technische Universität Dresden, http://nbn-resolving.de/urn:nbn:de:bsz:14-qucosa-70337, 2011
- (in preparation) Nicolai A., _An open-source hygrothermal transport solver reference implementation according to EN 15026_




