First check out the main repository, https://github.com/openeyes/openeyes.git and install [Vagrant](https://www.vagrantup.com/) and [VirtualBox](https://www.virtualbox.org/).

Change directory to where the code is checked out and run

```
vagrant up
```

This will create a virtual machine and provision it with the required software to run OpenEyes.

```
vagrant ssh
```

Once inside we can import the sample data and run the build

```
cd /var/www/
curl https://raw.githubusercontent.com/openeyes/Sample/master/sql/openeyes.sql | mysql openeyes -uopeneyes -poe_test
ant develop
```

This will mean that an instance of openeyes should be available at port 8888 on your localhost. http://localhost:8888.