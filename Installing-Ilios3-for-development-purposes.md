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
#These steps should be completed on development VM from within the /vagrant folder
# get the ilios 2 demo database
wget https://ilios-demo.ucsf.edu/latest_db/ilios_demosite_db.sql.gz
# create a mysql database
mysql -e "CREATE DATABASE ilios"
# add user and password to the database
mysql -e "GRANT ALL ON ilios.* TO ilios_user@localhost IDENTIFIED BY 'ilios_pass';"
# import the demo database
gunzip < ilios_demosite_db.sql.gz | mysql ilios
# run the upgrade script
mysql ilios < /vagrant/app/Resources/migrations/fromIlios2.sql
# cleanup
rm ilios_demosite_db.sql.gz
```
