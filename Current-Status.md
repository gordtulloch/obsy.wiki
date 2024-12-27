## Current Status
* Handling for Target searching and selection complete.
* Setup configuration tables complete.
* FITS file repository and database complete.
* Preliminary version of FITS file viewer complete.
* Automated cloud detection from any allsky camera that can produce a current image on disk complete.
* Support for rain detector (RG-11) to automatically park the telescope and close the dome/roof of the observatory complete. 
* Support for weather stations (Argent ADS-WS1) to determine if the weather is suitable for imaging operations complete.
* Support for Smoke and Aurora forecasts to assist in determining whether imaging operations can proceed complete.

Work remaining before initial alpha release:
* Automated calibration complete (needs testing)
* Target class specific Observation creation for DSO, Variable Star and Exoplanet classes (under way).
* Scheduling and building EKOS scripts (underway)

Testing in my backyard micro-observatory. 

Currently also working on sub-projects as follows:
* [EKOSProcessingScripts](https://github.com/gordtulloch/EKOSProcessingScripts) Scripts to use with EKOS to integrate with OBSY. For example a post-processing script that calibrates images, stores the FITS data files in a repository, and loads summary and image information into the OBSY database. (COMPLETE)
* [Photometry-Pipeline](https://github.com/gordtulloch/Photometry-Pipeline) Python script for processing of images via differential photometry (STARTED)
* [MLCloudDetect](https://github.com/gordtulloch/mlCloudDetect) Machine Learning based cloud detection for allsky cameras (COMPLETE)
* [PythonEkosFiles](https://github.com/gordtulloch/pythonEkosFiles) Python objects for reading and writing Ekos sequence and schedule files (STARTED)