A simple way of creating a development instance of the Ilios application is to use the tool Vagrant to create a quick virtual environment.

1. Go to [Vagrantup.com](http://vagrantup.com) and download Vagrant (v1.2.7) onto your local system where you will be installing the development instance of Ilios;

2. Go to [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and download VirtualBox onto your local system where you will be installing the development instance of Ilios;

3. Download and extract the latest version of the Ilios codebase from the most current stable release branch on [GitHub](https://github.com/ilios/ilios). Make sure you have included the directory named `puppet_manifests` and the file `Vagrantfile`;

4. Open a command line and navigate to the base Ilios directory (in which you will see the file called Vagrantfile);

5. If on a networked Windows machine, verify that the value for the variable `HOMEDRIVE` is set to the drive on which Ilios has been unpacked (eg, `set HOMEDRIVE=C:`);

6. type the command, `vagrant up`

7. Approximately 90 to 130 seconds later, Ilios should be installed. You can access Ilios via browser by going to `https://localhost:8443` and log in using the temporary default username `zero_user` and the password `Ch4nge_m3`.


**Additional Information:**

To access the database:
 ssh tunnel to the virtual server (`localhost:2222`) using a client such as PuTTY (if on Windows) or `ssh` (e.g. `ssh vagrant@localhost -p2222 -i ~/.vagrant.d/insecure_private_key`), or use the command `vagrant ssh` (if on Mac OS). If you use cygwin in Windows, set this: `alias vagrant=vagrant.bat` so you can run something like, `vagrant up`.

Once you have a tunnel connection started, log in with the username: `vagrant` password: `vagrant`. from there you may access the mysql database using root (no password). Once in mysql, make sure to select the `ilios_db`:

-- `vagrant@lucid32:~$ mysql -u root`

-- `mysql> use ilios_db`

* To destroy the instance at any time, use the command `vagrant destroy`

* To re-instantiate the instance, use the command `vagrant reload` 

* To completely rebuild the instance from scratch use the command `vagrant up`

* To restart the virtual machine and your existing dev instance after a shut down or restart, use the command `vagrant up`