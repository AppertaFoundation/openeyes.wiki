This document is intended as a quick start guide to setting up a basic openeyes installation for development. Fully expanded documentation is available on the [OpenEyes Website](http://www.openeyes.org.uk)

It assumes the reader has a webserver and mysql server setup, and simply wants to set up an instance of OpenEyes.

The following will all default to operating off the master branch, and assumes mysql db of `openeyes` with username `openyes`


    git clone git@github.com:openeyes/OpenEyes.git openeyes
    cd openeyes
    cp index.example.php index.php
    cp .htaccess.sample .htaccess
_optionally edit .htaccess to uncomment RewriteBase line_

    git submodule init
    git submodule update
    cd protected/config/local
    cp common.sample.php common.php
_edit common.php to enter db credentials, and set the environment to dev if appropriate_

    cd ../../
    mkdir runtime
    chmod a+w runtime
    mkdir modules
    cd modules
    git clone git@github.com:openeyes/eyedraw.git
    git clone git@github.com:openeyes/Sample.git sample
    cat sample/sql/openeyes.sql | mysql -u openeyes -p openeyes
