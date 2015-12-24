**NOTE: THIS DOCUMENT IS DEPRECATED**
Please refer to the readme file in the oe_installer repository for up-to-date information, as of release 1.12.



This document is intended as a quick start guide to setting up a basic openeyes installation for development. Fully expanded documentation is available on the [OpenEyes Website](http://www.openeyes.org.uk)

It assumes the reader has a webserver and mysql server setup, and simply wants to set up an instance of OpenEyes.

The following will all default to operating off the master branch, and assumes mysql db of `openeyes` with username `openyes`


    git clone git@github.com:openeyes/OpenEyes.git openeyes
    cd openeyes
    cp index.example.php index.php
    cp .htaccess.sample .htaccess
_optionally edit .htaccess to uncomment RewriteBase line_

Install composer from https://getcomposer.org/ and create the runtime folder with write for all

    composer update
    mkdir runtime
    chmod a+w runtime
_edit common.php to enter db credentials, and set the environment to dev if appropriate then import the sample data_

    curl https://raw.githubusercontent.com/openeyes/Sample/master/sql/openeyes.sql | mysql openeyes
