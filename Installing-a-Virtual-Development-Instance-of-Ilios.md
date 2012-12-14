A simple way of creating a development instance of the ilios application is to use the tool Vagrant to create a quick virtual environment.

1. Go to [Vagrantup.com](http://vagrantup.com) and download vagrant onto your local system where you will be installing the development instance of ilios;

2. Go to [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and download virtualbox onto your local system where you will be installing the development instance of ilios;

3. Go to the [Ilios GitHub repository](https://Github.com/ilios/ilios) and download the repository as a zip file; 

4. Unpack ilios to your local system;

5. Open a command line and navigate to the base ilios directory (in which you will see a file called Vagrantfile);

6. If on a networked Windows machine, verify that the value for the variable `HOMEDRIVE` is set to the drive on which Ilios has been unpacked (eg, `set HOMEDRIVE=C:`);

7. type the command, `vagrant up`

8. Approximately 90 to 130 seconds later, ilios should be installed. You can access ilios via browser by going to `https://localhost:8443`


**Additional Information:**

To access the database, ssh tunnel to the virtual server (`localhost:2222`) using a client such as PuTTY (if on Windows), or use the command `vagrant ssh` (if on Mac OS).

Log in with the username: `vagrant` password: `vagrant`. from there you may access the mysql database using root (no password). Once in mysql, make sure to select the ilios_db:

-- `vagrant@lucid32:~$ mysql -u root`

-- `mysql> use ilios_db`

* To destroy the instance at any time, use the command `vagrant destroy`

* To re-instantiate the instance, use the command `vagrant reload` 

* To completely rebuild the instance from scratch use the command `vagrant up`

* To restart the virtual machine and your existing dev instance after a shut down or restart, use the command `vagrant up`
