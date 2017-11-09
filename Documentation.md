# Villages cc 2.0 - Install instructions

## Requirements

OS: Ubuntu 16.04 (Production environment)  
Language: Python 2.7  
PostGIS 1.5 (This version must be respected or location features will not work)  
PostgreSQL 9.2  

## Database

###  Installing PostgreSQL 9.2

First go to this [url](https://www.postgresql.org/download/linux/ubuntu/) and follow the steps informed in the page

![Installing postgres](http://i.imgur.com/CI9q5VH.png)

After that run the commands:

> sudo apt-get install postgresql-9.2  
> sudo apt-get install postgresql-server-dev-9.2  
> sudo apt-get install postgresql-9.2-postgis-2.2  
> sudo apt-get install postgresql-9.2-postgis-scripts  

Note: Be sure that only **postgis-2.2** is installed by using the following command:

> sudo dpkg -l | grep postgres  

If any other version of postgres appears i.e. **postgresql-9.2-postgis-2.3**, use the command 
> sudo apt-get --purge remove postgresql-9.2-postgis-2.3

### Configuring postgres database user

Run the following commands:

Connect with postgres user
> sudo - su postgres

Run psql
> psql

Alter the password for the user postgres
> ALTER USER postgres WITH PASSWORD ‘123start!’;

Creating needed databases

> CREATE DATABASE villages_cc;  
> CREATE DATABASE villages_ripple;  

In order to login with the configured password, you must change a configuration on the file **pg_hba.conf** located at:

_/etc/postgresql/9.2/main/pg_hba.conf_
and edit the following line from “peer” to “md5”

![pg_hba.conf](http://i.imgur.com/zNplwdx.png)

Save the file and restart postgresql service:
> sudo service postgresql restart  

### Connecting to the database

> psql -d villages_cc -U postgres  

type the password "123start!"

If the connection succeeds, the database name will appear in the command line

![](http://i.imgur.com/IXhgVlw.png)

### Cloning and configuring the project

First of all, we need to clone the project from git

> sudo apt-get install git  

then:

**git clone https://github.com/villagescc/villagescc2.0.git**

After cloning the project, it is recommended to create a virtualenv to install all libs required. In order to do that we should firstly install virtualenv.

> sudo apt-get install virtualenv  
> virtualenv villages_venv  
> source villages_venv/bin/activate  

After activate the virtualenv we must install the required libraries. The file **“requirements.txt”** that is inside the project path will be used.
P.S: You may need to install **python-dev** in order to run psycopg2 library
use the command: 
> sudo apt-get install -y build-essential  
> sudo apt-get install python-dev  
> cd Villagescc_new_ui/  
> pip install -r requirements.txt  

### Database setup

Django will handle all database details before we can finally start the project.
Before doing that we must check if the database names are correct in the configuration file.
The configuration file must be on the following path: /etc/<your_user>/.villages_auth.json
You will find a template named villages_auth.json inside the project
The file must look like this:

> {  
>    "villages": {  
>      "db_user": "",  
>      "db_pass": "",  
>      "db_name": ""  
>    },  
>    "ripple": {  
>      "db_user": "",  
>      "db_pass": "",  
>      "db_name": ""  
>    },  
>     "mail": {  
>      "mail_user": "",  
>      "mail_pass": ""  
>    },  
>    "secret_key": "",  
>    "mailchimp_apikey": ""  
>  }  


After setting up the configuration file we will run Django management scripts to setup the database
P.S: In order to do that
With the virtualenv activated, go to the project’s path and run the following command:

> python manage.py migrate

### GEOIp Files

Inside Project's root there is two files (GeoIP.dat and GeoLiteCity.dat)
This two files must be copied to /usr/share/GeoIP

> cd /usr/share/GeoIP  
> sudo rm *  
> cd ~/Villagescc_new_ui/  
> sudo cp GeoIP.dat GeoLiteCity.dat /usr/share/GeoIP/  

**IMPORTANT!!!**

Before starting the project, if it is the first time you are running this project (and you are not from villages team) You will need to run a script called **populate_database_data.py (The file is in project's root)** in order to create the categories, subcategories and a super user that will allow you to access django admin
If everything goes well, we are ready to start the project
To start the project, simply run the following command (with the virtualenv activated):
> python manage.py runserver  

or you can use any IDE of your preference