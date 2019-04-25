This Wiki contains information from all Tech Reviews done over the course of this project in order to give a user insight into the logic defining decisions made regarding technology packages applied to our code base.

# Chemical Kinetics
This package is helpful for chemistry related problems written in Python, including kinetics, thermodynamics, etc. It includes classes for representing substances, reactions, and systems of reactions. Additional functions are suitable for balancing reactions, analyzing solutions for common chemical kinetic differential equations, and plotting interactive kinetic models derived from well established physical chemistry formulas.  There are associated optional dependent packages listed in the chempy documentation that are useful with solving initial value problems, ode's, and systems of non-linear equations. 

This package will be useful for future integration of reactor kinetics with our raman decomposition module.

We will apply an Arrhenius model supplied by the decomposition rates found by Raman peak information; for more information see the wiki for Substance Decomposition. 

### [Link to the chempy github package](https://github.com/bjodah/chempy)
Dahlgren, (2018). ChemPy: A package useful for chemistry written in Python. Journal of Open Source Software, 3(24), 565, https://doi.org/10.21105/joss.00565

### [Link to the chemical_kinetics_dev Juypter Notebook](https://github.com/raman-noodles/raman-spectra-decomp-analysis/blob/master/chemical_kinetics_dev.ipynb)

# Data Management
The analysis of decomposing supercritical fluids via Raman spectroscopy requires the comparison of a large number of spectra collected across a range of process parameters. To minimize processing power during analysis, it is convenient to fit the spectra data a single time and store the fit results in an external file. [HDF5](https://en.wikipedia.org/wiki/Hierarchical_Data_Format) (hierarchical data format 5) allows the convenient storage of these fit results, while also allowing for easy access to the results in the future without the need to refit the data. The HDF5 file type contains levels of group and datasets that allow for a recognizable organization of data similar to directories and files. In python, the HDF5 file type is supported through the [h5py](https://www.h5py.org/) module.

This module will be useful since it will allow all the spectral data for a set of experiments can be stored in one convenient file. This way, the resource intensive step of fitting the peaks in Raman spectra data does not need to be repeating each time a single peak's decomposition trend is observed. 

# Supercomputer Capabilities
When writing code our goal is not only to enable read-ability and user friendliness, but also *[elizabeth re-fill in here]*

## UW Hyak Supercomputer
The below information is specifically for 
- [Python code and Hyak](https://wiki.cac.washington.edu/display/hyakusers/Hyak+python+programming)
- [Juypter Notebooks and Hyak](https://wiki.cac.washington.edu/display/hyakusers/Hyak_IPython_Jupyter)
- File transfer to Hyak:
  - [From a Mac Machine](https://wiki.cac.washington.edu/display/hyakusers/Hyak+Mac+file+transfer)
  - [From a Windows Machine](https://wiki.cac.washington.edu/display/hyakusers/Hyak+Windows+file+transfer)
  - [From a Linux Machine](https://wiki.cac.washington.edu/display/hyakusers/Hyak+Linux+file+transfer)

# Machine Learning
**[Elizabeth fill in by 5/3/2019]**



