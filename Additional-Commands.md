# Obsy command line utilities

Required Commands are as follows:
It is a good idea to run these commands at least once to populate tables in Obsy. The following additional commands can be run using the Docker exec function:

* createsuperuser - add a superuser to the user database.
* migrate - update all database structures

Utility Commands are as follows:
* delete_all_targets - delete all targets in the targets table
* load_repo - load all fits files in the incoming directory to the repository
* create_sequences - Create sequences to apply calibration frames, create master bias,dark,flat frames for lights (run before calibrate_repo)
* calibrate_repo - calibrate all light frames
* sync_repo - clear fitsFile and fitsSequence tables and rebuild them from the repository FITS headers
* clear_repo - wipe out fitsFile and fitsSequence tables
* gen_target_daily - Set rise/set/transit times for all targets (too slow to do on the fly for very large target lists)
* 
