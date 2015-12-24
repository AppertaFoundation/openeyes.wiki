**THIS DOCUMENT IS DEPRECATED**

As of release 1.12, installation is performed from the oe_installer repository. Please refer to the README file there for more information.


-------------------------------------------


First check out the main [repository](https://github.com/openeyes/openeyes.git) and install [Vagrant](https://www.vagrantup.com/) and [VirtualBox](https://www.virtualbox.org/).

Change directory to where the code is checked out and run

```
vagrant up
```

This will create a virtual machine and provision it with the required software to run OpenEyes.

```
vagrant ssh
```

Will open a connection to virtual machine. For windows users this process is slightly different, Vagrant provides details on the [process](https://github.com/Varying-Vagrant-Vagrants/VVV/wiki/Connect-to-Your-Vagrant-Virtual-Machine-with-PuTTY). Once inside we can import the sample data and run the build.

```
cd /var/www/
curl https://raw.githubusercontent.com/openeyes/Sample/master/sql/openeyes.sql | mysql openeyes -uopeneyes -poe_test
ant develop
```

This will mean that an instance of openeyes should be available at port 8888 on your localhost. http://localhost:8888.

If you encounter problems, try looking at
[Start-Problems-With-Vagrant](https://github.com/openeyes/OpenEyes/wiki/Start-Problems-With-Vagrant)
