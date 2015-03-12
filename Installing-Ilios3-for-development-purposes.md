## Prerequisites

* PHP 5.4+
* Composer
* GitHub account


## Installation

### Get the code

```bash
git clone git@github.com:ilios/ilios.git
cd ilios
```

### Run composer

```bash
composer install
```

### Set up the database

```bash
# get the ilios 2 demo database
wget https://ilios-demo.ucsf.edu/latest_db/ilios_demosite_db.sql.gz
# create a mysql database
mysql -u ilios_user -p -e "CREATE DATABASE ilios"
# import the demo database, password is 'ilios_pass'
gunzip < ilios_demosite_db.sql.gz | mysql -u ilios_user -p ilios
# run the upgrade script
mysql -u ilios_user -p ilios < ./app/Resources/migrations/fromIlios2.sql
# cleanup
rm ilios_demosite_db.sql.gz
```
