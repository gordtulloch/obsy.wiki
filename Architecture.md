## Technology Architecture
The two primary components of OBSY are:

* **Obsy-Web** - using the SQL database populated by MCP operations, the web site provides a user interface where the user can select targets, view collected data, analyze and report on the data, and configure the overall system. Schedules are then created to drive MCP operations. This code is built in Python and Django.

* **MCP.py (Master Control Program(s))** is a pair of Python based services which control all integration with **INDI**, **KStars/EKOS**, Weather, Rain, **INDI-Allskycam**, and machine learning based cloud detection. There are two scripts - **oMCP.py** to run on observatory nodes, and **tMCP.py** to run on Telescope nodes. Initially this code will be very specific to my personal installation but will be generalized over time. Results are stored in a SQL database for use by the OBSY User interface, with assets (eg FITS files with images) stored in a Data Repository linked to the database. MCP will also initiate jobs such as automated master generation, calibration of images, and stacking of sequences of images (depending on Target attributes).
** The Observatory (oMCP.py) script will manage the dome or roof, allsky camera integration for cloud detection, weather and rain detectors. This code will also park and unpark the scope based on the roof state so the roof can't move unless the scope is parked. 
** The Telescope (tMCP.py) will integrate with KStars/EKOS via Dbus to operate the telescope, mount, cameras, focuser, filter wheel, etc. All workloads will be operate via EKOS Scheduler and Sequence XML files. Other post-processing will be done via local Python scripts invoked from within the EKOS Schedules and Sequences.

OBSY-Web will run on Linux/Unix environments native or under Docker, with all development occurring on Ubuntu Desktop. All code is written in Python3 with web infrastructure provided by Django. Celery and Beat used for async and timed task execution with RabbitMQ as a communications channel. RabbitMQ will be used for communications between Obsy nodes however this function may only be used in Obsy Pro.


All MCP components reside in the repository at https://github.com/gordtulloch/MCP.

Initially the SQL Database will be SQLite but will be easily migrated to MySQL or Postgres.