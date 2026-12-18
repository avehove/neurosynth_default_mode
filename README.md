# Neurosynth default mode network 
Name: Anastasia van den Hove
Date completed: 19.12.2026
Neurosynth page of the concept: https://neurosynth.org/analyses/terms/default%20mode/

# Description
This project is for visualisation of fMRI meta-analysis data from Neurosynth for the concept "default mode". It visualises the uniformity test map for the term "default mode" on top of an anatomical brain scan. This code finds the data files automatically, plots statistical maps with nilearn and shows a hitogram of the positive z-scores. The brain map shows which brain regions are associated with the default mode network based on the available studies. 

# Table of contents 
 1. Files in this repository 
 2. Which packages were used?
 3. How to use the notebook?

 # Files in this repository 
 - "neurosynth_defaultmode.ipynb": the main Jupyter notebook with the whole home assignment (code and comments)
 - "brain_map.png: the picture of the statistical map on the anatomical scan
 - "anatomical.nii.gz": neurosynth data 
 - "default mode_uniformity-test_z_FDR_0.01.nii.gz": neurosynth data 
 - "Pull request screenshot.png": screenshot of my feedback on a classmate's code 
 
 # Which packages were used?
 - Python 
 - nilearn
 - nibabel
 - matplotlib

 # How to use the notebook?
 1. Create a conda environment with the aforementioned packages.
 2. Put the two files with neurosynth data in the same folder as the notebook.
 3. Open the Jupyter notebook and run all cells. 
 

