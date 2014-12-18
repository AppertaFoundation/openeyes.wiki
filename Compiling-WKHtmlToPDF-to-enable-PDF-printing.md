OpenEyes supports both HTML and PDF printing.  HTML is the default print method but is very limited and doesn't look great on the page.  For much better printing support we recommend compiling WKHtmlToPDF with the patched QT library.

If possible you should use the Ubuntu packages on the wkhtmltopdf website, if there is one for your version.  If there isn't, the following process should compile it correctly on Ubuntu machines:

Install the dependencies for compiling:

    sudo apt-get install build-essential qt4-qmake libxext-dev libfontconfig1-dev libfreetype6-dev libx11-dev libxcursor-dev libxext-dev libxfixes-dev libxft-dev libxi-dev libxrandr-dev libxrender-dev libjpeg-dev libpng-dev ghostscript

Check out the wkhtmltopdf repo from github:

    git clone git@github.com:wkhtmltopdf/wkhtmltopdf.git

Initialise and update the submodules:

    cd wkhtmltopdf
    git submodule init
    git submodule update

Run the compile script:

    ./scripts/build.py posix-local

Once it's finished you should be able to copy the compiled binary to /usr/local/bin/ on your system so that OpenEyes can find it:

    sudo mkdir -p /usr/local/bin
    sudo cp static-build/posix-local/wkhtmltox-*/bin/wkhtmltopdf /usr/local/bin/wkhtmltopdf

Then to enable it you'll want to set:

    'event_print_method' => 'pdf',

in your config/local/common.php.

You may also want to tweak some of the other config params prefixed with wkhtmltopdf_ (which you can see in config/core/common.php).  These allow you to tweak the margins and set the content of the footer.