# Estimating volume flux into a spreading volcanic cloud from geostationary satellite imagery


A series of Jupyter Notebooks for ultimately estimating volume flux of material into a spreading volcanic cloud

Repository contains four notebooks, a conda environment yaml file, and three text files required for the non-axisymmetric model (Notebook 4) which are contained within the non-dimensional-solution zip folder. 

This repository accompanies the work in Tanner et al. (in prep), and example satellite data can be found in the linked zenodo directory (to be added soon). All results from this work are also included in the zenodo directory.

## Contents:
Notebook 1 processes geostationary satellite data and produces imagery of the eruption

Notebook 2 processes this imagery to determine the outline and area of the volcanic cloud

Notebook 3 uses ERA5 and/or atmospheric soundings to determine required atmospheric and eruption parameters required to run spreading rate models.

Notebook 4 contains a range of axisymmetric and a non-axisymmetric spreading rate model, and calculates a range of model metrics. It also compares resulting volume flux estimates between eruptions.
