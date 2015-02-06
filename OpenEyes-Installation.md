# OpenEyes Installation Guide

Updated: 05/02/2015
Against: OpenEyes v1.5

This document details how to install OpenEyes on Ubuntu Linux.

We recommend deploying OpenEyes on the LTS releases of Ubuntu Server, which at the time of writing is 12.04.  It is technically possible to deploy OpenEyes on any distribution of Linux but this is not currently supported by the OpenEyes core team.

To start you will need a server with a fresh installation of Linux.  Make sure you get the server version of Ubuntu rather than the desktop version.  This is available from http://www.ubuntu.com/download/server/download.

The installation of Ubuntu Server itself is not covered by this document, but the process is fairly straightforward.  There is no need to select any specific packages when installing Linux, and you can safely leave all system package options deselected as the required packages for OpenEyes can be installed manually.

1. Make sure the system package cache is up to date:

	<code>$ sudo apt-get update</code>

1. Install git:

	<code>$ sudo apt-get install git-core</code>

1. Install the Apache webserver and PHP

	<code>$ sudo apt-get install libapache2-mod-php5 php5-cli php5-mysql php5-ldap</code>

1. Install MySQL

	<code>$ sudo apt-get install mysql-server</code>

	Note: be sure to use a strong password for the root MySQL user.

1. Create the OpenEyes database

	Open the MySQL command shell

	<code>$ mysql -uroot -p</code>
	(Enter your MySQL root password at the prompt)

	Create the openeyes database and a mysql user to use with it.  Replace ‘PASSWORD’ in the following GRANT command with a strong password.

	<pre><code>mysql&gt; create database openeyes;
Query OK, 1 row affected (0.00 sec)
</code></pre>

	<pre><code>mysql&gt; grant all privileges on openeyes.* to openeyes@localhost identified by 'PASSWORD';
Query OK, 0 rows affected (0.00 sec)
</code></pre>

	<pre><code>mysql&gt; flush privileges;
Query OK, 0 rows affected (0.00 sec)
</code></pre>

	<code>mysql&gt; quit</code>

1. Use sudo to become root

	<code>$ sudo bash</code>
	(enter your user account password)

1. Set required MySQL configuration parameters.

	To do this you need to edit the file /etc/mysql/my.cnf with your favourite text editor.  Add the lines shown below to the file, ensuring that they are added in the correct sections [client] and [mysqld].

	<pre><code>[client]
port            = 3306
socket          = /var/run/mysqld/mysqld.sock
default-character-set=utf8
</code></pre>

	<pre><code>[mysqld]
init_connect='SET collation_connection = utf8_general_ci'
init_connect='SET NAMES utf8'
character-set-server = utf8
collation-server = utf8_general_ci
innodb_file_per_table = 1
lower_case_table_names = 1
default_storage_engine = INNODB
</code></pre>

	Restart MySQL to activate the configuration changes

	<code>/etc/init.d/mysql restart</code>

1. Check out the OpenEyes code from github

	<pre><code># cd /var/www
# git clone https://github.com/openeyes/OpenEyes.git openeyes
</code></pre>

1. By default github will give you the master branch of the code. 

	This is the latest stable version of the code. You can confirm which branch you are on:
	
	<pre><code># cd /var/www/openeyes</code>
<code># git branch</code>
<code>* master</code></pre>
    
1. Initialise the yii framework:

	<pre><code># cd /var/www/openeyes
# git submodule init
# git submodule update
</code></pre>

1. Copy the example index.php file in place

	<pre><code># cd /var/www/openeyes
# cp index.example.php index.php
</code></pre>

1. Copy the sample .htaccess file in place
	<pre><code># cd /var/www/openeyes
# cp .htaccess.sample .htaccess
</code></pre>

**NB** If you plan to use apache 2.4.x you **must** modify the .htaccess file

<code><pre>
<notextile><IfVersion < 2.4.4></notextile>
<notextile><IfModule filter_module></notextile>
FilterDeclare   COMPRESS
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $text/html
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $text/css
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $text/plain
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $text/xml
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $text/x-component
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $application/javascript
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $application/json
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $application/xml
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $application/xhtml+xml
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $application/rss+xml
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $application/atom+xml
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $application/vnd.ms-fontobject
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $image/svg+xml
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $application/x-font-ttf
FilterProvider  COMPRESS  DEFLATE resp=Content-Type $font/opentype
FilterChain     COMPRESS
FilterProtocol  COMPRESS  DEFLATE change=yes;byteranges=no
<notextile></IfModule></notextile>
<notextile></IfVersion></notextile>

<notextile><IfVersion >= 2.4.4></notextile>
<notextile><IfModule filter_module></notextile>
FilterDeclare   COMPRESS
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'text/html'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'text/css'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'text/plain'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'text/xml'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'text/x-component'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'application/javascript'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'application/json'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'application/xml'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'application/xhtml+xml'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'application/rss+xml'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'application/atom+xml'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'application/vnd.ms-fontobject'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'image/svg+xml'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'image/x-icon'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'application/x-font-ttf'"
FilterProvider  COMPRESS  DEFLATE "%{Content_Type} = 'font/opentype'"
FilterChain     COMPRESS
FilterProtocol  COMPRESS  DEFLATE change=yes;byteranges=no
<notextile></IfModule></notextile>
<notextile></IfVersion></notextile>
</code></pre>

1. Copy the sample configuration file in place

	<pre><code># cd /var/www/openeyes
# mkdir protected/config/local/
# cp protected/config/local.sample/common.sample.php protected/config/local/common.php
</code></pre>

1. Open the common.php file with your favourite text editor and set the database configuration at the top to the details of the database and mysql user account you created in step 6.

	<pre><code>return array(
  'components' => array(
    'db' => array(
      'connectionString' => 'mysql:host=localhost;dbname=openeyes',
      'username' => 'openeyes',
      'password' => 'PASSWORD',
    ),
</code></pre>

	The section immediately underneath the ‘db’ section is ‘db_pas’.  This is used to define a second database connection for pulling patient data in from a PAS system.  If you need this, you’ll need to configure it with the connection details for your PAS system.  If (as is more likely) you don’t need this, then you can simply disable it in the params section - see the next step.

16. In the common.php file there is a ‘params’ section which has various configuration parameters for the OpenEyes application.  Some of the core configuration variables are detailed below. The sample configuration files should contain a comprehensive list.

	**use_pas**

	Whether to use a PAS system defined in the db_pas clause (discussed in the previous step).  This should be set to false if you do not wish to use a PAS or true if you do.

	**pseudonymise_patient_details**

	If set to true this will randomise any patient data coming back from a PAS system.  This is useful if you need to run OpenEyes with a PAS database connection in an environment which is not completely secure.  All patient data is randomised before being stored in the openeyes database so any access to the OpenEyes installation will not cause real patient data to be leaked.

	**ab_testing**

	This flag disables some of the authentication mechanisms in order to perform load testing with the Apache benchmark utility ‘ab’.  This should be set to false unless you specifically need to perform load testing.  When enabled, most authentication mechanisms in the application are disabled so it should never be enabled when the system contains real patient data.

	**auth_source**

	This defines how users will authenticate to OpenEyes, possible values are:  BASIC - users are authenticated against the local openeyes database only using SHA1 password hashes.

	LDAP - users are authenticated against an LDAP server, such as an Active Directory domain controller.

	If auth_source is set to ‘LDAP’, the following additional options are available to configure the LDAP connection: 

	<pre><code>ldap_server
ldap_port
ldap_admin_dn
ldap_password
ldap_dn
</code></pre>

	These define the LDAP connection according to the LDAP standard.  If you need help configuring these parameters you should contact the administrator of your LDAP server or Active Directory domain controller.

	**environment**

	This defines whether the OpenEyes instance is a live instance or a development instance and how errors are handled.  Possible values are:

	dev - Application errors are displayed in full in the browser with as much detail as possible, stack traces, which line of code caused the fault, etc.

	live - Application errors are trapped and logged to the application log (at protected/runtime/application.log) and a static error page is displayed to the user.  The static error pages for both 404 and 500 errors are in protected/views/.  The pages display a helpdesk phone number and email address which are defined by the configuration parameters helpdesk_phone and helpdesk_email respectively.

	**watermark**

	This allows a watermark banner to be displayed on all pages of the OpenEyes application.  The banner is shown as white text on a red bar at both the top and bottom of the page.  If this is desired, you simply set the watermark to the text you want to be displayed.  This option is useful to display messages to users of the application regarding system problems, planned maintenance etc.

	**watermark_admin**

	The same as watermark but is only displayed to users with the admin role.

	**watermark_description**

	Similar to watermark but is shown as an additional pink banner underneath the top watermark banner, and only on the login page.

	**google_analytics_account**

	Allows a Google Analytics account to be used to collect visitor statistics from OpenEyes.  If you want to use Google Analytics you should set this to the identifier of the site as it’s configured in your Analytics account.  This is usually an alphanumeric code beginning with ‘GA’.

	**local_users**

	Defines a list of users to be authenticated locally when LDAP authentication is enabled.  The default users ‘admin’ and ‘username’ are typically in this list.

1. Set world-writable permissions for the assets, cache and runtime directories

	<pre><code># mkdir /var/www/openeyes/protected/runtime
# mkdir /var/www/openeyes/cache
# mkdir /var/www/openeyes/protected/cache
# chmod 777 /var/www/openeyes/assets /var/www/openeyes/cache /var/www/openeyes/protected/cache /var/www/openeyes/protected/runtime
</code></pre>

1. Decide which modules you want to use.  

	A list of the current stable modules can be found in the [Project overview](https://github.com/openeyes/OpenEyes/wiki#wiki-project-overview) section of the wiki.

19. Example module: install the Operation note module and the eyedraw widget dependency

	<pre><code># cd /var/www/openeyes/protected/modules
# git clone https://github.com/openeyes/EyeDraw.git eyedraw
# git clone https://github.com/openeyes/OphTrOperationnote.git OphTrOperationnote
</code></pre>

	Edit protected/config/local/common.php and add the Operation note module to the modules array, so it looks like this:

	<pre><code>'modules' => array(
  'OphTrOperationnote',
),
</code></pre>

	Note that only the event type modules need to be added here, eyedraw provides widgets that the event type modules can use but isn’t an event type module itself and so doesn’t need to be included in this array.

20. Optional: install the sample data module and import the sample data set.  

	This is useful if you want to explore OpenEyes or develop modules but have no PAS system to import patient data from.  The base dataset doesn’t include any patients, but the sample data contains a set of random data which will allow you to use all parts of the application straight out of the box. 

	<pre><code># cd /var/www/openeyes/protected/modules
# git clone https://github.com/openeyes/Sample.git sample
# cat /var/www/openeyes/protected/modules/sample/sql/openeyes.sql | mysql -uroot -p -D openeyes
</code></pre>

	(Enter your MySQL root password at the password prompt)

21. Run the migrations to set up the database schema

	<pre><code># cd /var/www/openeyes/protected
# ./yiic migrate
</code></pre>

	(Type yes at the prompt to confirm you want to apply the migrations. Note that if you imported the sample dataset in step 22 then there may not be any migrations to run at this point.)

23. Optional: run module-specific migrations for the modules you want to use

	<pre><code># ./yiic migratemodules</code></pre>

24. Create an Apache vhost for the OpenEyes instance.  Replace ‘hostname’ with the hostname allocated to the server you’re installing the application on.

	The vhost should be created as /etc/apache2/sites-available/openeyes using your favourite text editor.  Here is an example vhost:

	<pre><code>&lt;VirtualHost *:80&gt;
	ServerName hostname

	DocumentRoot /var/www/openeyes
	&lt;Directory /var/www/openeyes&gt;
		Options FollowSymLinks
		AllowOverride All
		Order allow,deny
		Allow from all
	&lt;/Directory&gt;

	ErrorLog /var/log/apache2/openeyes-error.log
	LogLevel warn
	CustomLog /var/log/apache2/openeyes-access.log combined
&lt;/VirtualHost&gt;
</code></pre>

25. Activate the mod_rewrite Apache module (IF NOT ALREADY DONE):

	<pre><code># cd /etc/apache2/mods-enabled
# ln -s ../mods-available/rewrite.load
</code></pre>

26. Enable the new site:

	<pre><code># sudo a2ensite openeyes
# sudo apache2ctl restart
</code></pre>

	At this point, you should now be able to browse to http://hostname/ and see the OpenEyes login screen.  (Remember to replace ‘hostname’ with the hostname of your server).

	By default you can log in with username ‘admin’ and password ‘admin’.
 