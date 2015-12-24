**PLEASE NOTE:**

This installation guide is deprecated. The only supported method for running under windows is to run virtual machine software, and configure an Ubuntu server within that. Full details are in the README of the oe_installer repository.



##Introduction

This document gives instructions for setting up a test / development environment of OpenEyes running on Windows 7 SP1.


##Turning off UAC

User Account Control (UAC) is a security system enabled by default on Windows 7. You will need to disable it before continuing.

From your start menu type UAC into the search box and select 'Change User Account Control settings'.

To disable UAC drag the slider all the way to the bottom and click OK.

You will be prompted to confirm you choice. Click OK.

##Installing XAMPP

XAMPP is a free and open source web server package that includes Apache HTTP Server, MySQL database, PHP and Perl.

Download and run XAMPP for Windows Installer from http://www.apachefriends.org/

Follow the steps to complete installation of XAMPP. Apache, MySQL, PHP and phpMyAdmin are required to complete this installation guide.

It is recommended you install to c:\xampp\.

Load the XAMPP Control Panel and click the Apache Config button, select Apache Config (httpd.conf).

This will load the Apache config file. Find the line 

<code>Listen 80</code>

and replace it with

<code>Listen 8080</code>

Save and exit the document. This will change the port that Apache runs on prevent and conflicts with other Windows processes.

From the XAMPP control panel Start Apache and MySQL.

If windows firewall is enabled you will be prompted to allow Apache to communicate through your firewall. Click Allow access.

Verify XAMPP is installed successfully by navigating to http://localhost:8080/ in your web browser.

##Installing OpenEyes and Sample Data

Download Git for Windows from http://msysgit.github.io/ 

Install Git for Windows with default options.

Once installed go to your start menu and type 

<code>git bash</code>

into the search box. Load Git Bash and type the following into the Git Bash window

<code>git clone https://github.com/openeyes/OpenEyes.git c:/xampp/htdocs/openeyes</code>

Once completed type

<code>git clone https://github.com/openeyes/Sample.git c:/openeyessql/</code>

This will place sample SQL data in the c:\openeyessql\ directory.

To initialise the Yii framework:

<code>cd c:/xampp/htdocs/openeyes</code>

<code>git submodule init</code>

<code>git submodule update</code>

Close Git Bash.

##Creating the OpenEyes Database

Open c:\xampp\php\php.ini in a text editor and find the line

<code>post_max_size=8M</code>

replace this with 

<code>post_max_size=100M</code>

now find the line

<code>upload_max_filesize=2M</code>

and replace with

<code>upload_max_filesize=100M</code>

Save and exit the document.

From the XAMPP control panel restart the Apache service.

These modifications will allow you to upload the sample data via phpMyAdmin.

Navigate to http://localhost:8080/phpmyadmin/

Click the databases tab and create a new database and name it openeyes.

Select the newly created openeyes database from the left panel.

Select the import tab and navigate to C:\openeyessql\sql

Select the sql file you want to import then press the Go button.

##Final Configuration

In the folder C:\xampp\htdocs\openeyes\

rename index.example.php index.php

In the folder C:\xampp\htdocs\openeyes\protected\config\local

rename common.sample.php common.php

Navigate to C:\xampp\htdocs\openeyes\protected and create a new folder called runtime.

From the folder c:\xampp\htdocs\openeyes

rename .htaccess.sample .htaccess

If you are using explorer to rename you will get an error stating .htaccess is not a valid file name. The workaround is to add a trailing dot to .htaccess. when renaming in explorer. Alternatively rename from the command prompt. If you can't see this file, configure windows to show hidden files or rename it using the command prompt.


##Running OpenEyes
Navigate to http://localhost:8080/openeyes/

If everything is setup correctly you should see the OpenEyes login box.

Login with admin / admin

Type into the search box

<code>Violet Coffin</code>

You can now explore the OpenEyes system.