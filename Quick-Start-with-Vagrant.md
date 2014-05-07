Start by checking out the code. I'm going to endorse cloning it into `~/code/openeyes`

```
mkdir -p ~/code
git clone https://github.com/openeyes/openeyes.git ~/code/openeyes
```

We currently use submodules to pull in dependencies, so we'll need to sort that out. We'll need to be in `~/code/openeyes` for all the steps from hereon in.

```
cd ~/code/openeyes
git submodule init
git submodule update
```

Openeyes is modular. At the very least, to make it useful for development, you're going to want Sample so there's some data to play with and it becomes magically possible to actually use the openeyes interface. We'll also grab the Operation Booking module and the eyedraw module:

```
git clone https://github.com/openeyes/sample.git protected/modules/sample
git clone https://github.com/openeyes/OphTrOperationbooking.git protected/modules/OphTrOperationbooking
git clone https://github.com/openeyes/eyedraw.git /protected/modules/eyedraw
```

Now it's time to spin up the virtual machine:

```
vagrant up
```

If you now wait several minutes, then hopefully the VM build will go without a hitch.

We now need to enable these modules. Open protected/config/local/common.php and find the 'modules' key (line 79 at the time of writing) that looks like this:

```
modules => array(),
```

Change it to list the modules we've enabled (sample is not required):

```
modules => array(
    'OphTrOperationbooking',
    'eyedraw',
),
```

We now need to ssh into the built virtual machine:

```
vagrant ssh
```

Once inside that machine, we can deploy the sample data:

```
cd /var/www/
mysql -uopeneyes -poe_test openeyes < protected/modules/sample/sql/openeyes+ophtroperationbooking.sql
bin/migrate-all.sh
```

Visiting `http://localhost:8888/` in your browser on your local machine should forward to the VM and you should be able to get cracking!