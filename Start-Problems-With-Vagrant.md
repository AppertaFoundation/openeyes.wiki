**THIS DOCUMENT IS DEPRECATED**

As of release 1.12, installation is performed from the oe_installer repository. Please refer to the README file there for more information.


-------------------------------------------



## Problems running composer during 'vagrant up'

If you receive errors/warning about an outdated version of Guest Additions, a simple fix is to run this command on your host:

```
vagrant plugin install vagrant-vbguest
```

This will re-build guest additions on your guest VM to match your VM software version. You should then be able to run vagrant up.


If you get errors similar to this:

```
Failed to download zendframework/zend-stdlib from source: Failed to clone git@github.com:zendframework/Component_ZendStdlib.git via git, https, ssh protocols, aborting.

- git://github.com/zendframework/Component_ZendStdlib.git
  fatal: remote error: 
    Repository not found.

- https://github.com/zendframework/Component_ZendStdlib.git
  fatal: Authentication failed

- git@github.com:zendframework/Component_ZendStdlib.git
  Warning: Permanently added 'github.com,192.30.252.129' (RSA) to the list of known hosts.
  Permission denied (publickey).
  fatal: The remote end hung up unexpectedly

    Now trying to download from dist
  - Installing zendframework/zend-stdlib (2.2.10)
    Downloading: Connecting...

                                                                                                                                                     
  [Composer\Downloader\TransportException]                                                                                                           
  The "https://api.github.com/repos/zendframework/Component_ZendStdlib/zipball/69f7b2d620794482b9b355fa25376a5cc759ac22" file could not be download  
  ed (HTTP/1.1 404 Not Found)                                                                                                                        
```


You should run the following commands within the host (vagrant ssh will give you a shell on the vm):                                                                                                                                                     

```
cd /var/www
./composer.phar update
sudo mv composer.phar /usr/bin/composer
ant develop
```


## Permissions errors on /assets directory on OS X

If you are having problems with the assets directory (write permissions), delete the /assets directory on the host and re-create it with 777 permissions, then reload the website. If the assets within the directory subsequently have 501:dialout permissions/ownership, this is a problem with NFS. It can be cured by deleting and re-creating the /assets directory, chown to root:0 and set permissions 777 (all on the host), then run 
```
vagrant reload
```

More information is [Here](https://groups.google.com/forum/#!topic/vagrant-up/qXXJ-AQuKQM)

## Database importing

The sample database is blank (containing table defs only). It is better to import the test database from release 1.11. You should drop the database and create a blank one before importing this file.
```
wget https://raw.githubusercontent.com/openeyes/Sample/release/v1.11/sql/openeyes_testdata.sql
mysql openeyes -uopeneyes -poe_test < openeyes_testdata.sql 
```

