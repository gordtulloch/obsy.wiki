It is a good idea to run these commands at least once to populate tables in Obsy. The following additional commands can be run using the Docker exec function:

docker exec -d obsy_web_1 ./manage.py _command_ 

Commands are as follows:

* createsuperuser - add a superuser to the user database.
* migrate - update all database structures
* delete_all_targets - delete all targets in the targets table (does not include the variable star or exoplanet tables)
* refresh_exoplanets - load the Exoplanet database directly from https://exoplanetarchive.ipac.caltech.edu
* refresh_gcvs - load the General Catalog of Variable Stars from standard_data/iii.txt
* refresh_simbad_types - load SIMBAD type entries from standard_data/targets_simbadtype.csv

Do a docker ps to confirm the container name if obsy_web_1 doesn't work.
