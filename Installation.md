While the software is not complete and still has significant code to be developed if you insist on trying it out here's how to install it.

# Install Obsy
To install obsy you need to do the following (assuming a Linux computer). The crontab command will install a crontab that runs some nightly tasks such as 
updating target rise/transit/set times and running the FITS file import routines. Edit this file to set the paths properly before running crontab!

    git clone https://www.github.com/gordtulloch/obsy.git
    cd obsy
    python -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    ./manage.py migrate
    ./manage.py createsuperuser
    crontab crontab.obsy
    crontab -l
    ./manage.py runserver 0.0.0.0:8000


    Connect to http://localhost:8000 and enter superuser credentials

## Update Obsy
To update Obsy you need to pull the new version from Github.

    cd obsy
    git pull
    source .venv/bin/activate
    pip install -r requirements.txt
    ./manage.py migrate
    ./manage.py runserver 0.0.0.0:8000





