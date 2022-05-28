# Introduction

In today's presentation we will learn how to deploy a Flask application to Apache, a [WSGI](https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface) compliant web server.

## Review

See previous presentation at, https://github.com/va7sdf/vicpimakers-flaskdemos/wiki


## Install Prerequisites

Install Python 3.x with PIP and virtual environment modules

    sudo apt install python3 python3-pip python3-venv

Install Apache

    sudo apt install apache2

Install mod_wsgi for Apache

    sudo apt install libapache2-mod-wsgi-py3

## Create Site

Either clone or copy your site directory to /var/www.  (I prefer the latter to make juggling the ownership / permissions easier.)

Create a repos directory and move into it

    mkdir ~/repos; cd repos

Clone the demo site while in the repos directory

    git clone git@github.com:va7sdf/vicpimakers-flaskapachedemo.git

Copy the demo site to /var/www/

    sudo cp -R ~/repos/vicpimakers-flaskapachedemo /var/www/

Create a Python virtual environment

    python3 -m venv venv

Activate the virtual environment

    source venv/bin/activate

Install the required Python modules for the app

    pip install -r requirements.txt

Change ownership of site directory and files

    sudo chown -R www-data:www-data /var/www/vicpimakers-flaskapachedemo

## Configuration

Create a WSGI config file in the root of your site<br />
(this file is included in the git repository, so you can skip creating it)

    sudo vi /var/www/vicpimakers-flaskapachedemo/vicpimakers-flaskapachedemo.wsgi

Copy the following to the config file

```
python_home = '/var/www/vicpimakers-flaskapachedemo/venv'

import sys
import site

python_version = '.'.join(map(str, sys.version_info[:2]))
site_packages = python_home + '/lib/python%s/site-packages' % python_version

site.addsitedir(site_packages)

sys.path.insert(0, '/var/www/vicpimakers-flaskapachedemo')
from app import app as application
```

Create an Apache virtual host

    sudo vi /etc/apache2/sites-available/vicpimakers-flaskapachedemo.conf

Copy the following to the config file

```
<VirtualHost *:80>
  ServerName vicpimakers-flaskapachedemo.com
  ServerAdmin meetup@celesta.ca
  WSGIScriptAlias / /var/www/vicpimakers-flaskapachedemo/vicpimakers-flaskapachedemo.wsgi
  <Directory /var/www/vicpimakers-flaskapachedemo/vicpimakers-flaskapachedemo/>
    Order allow,deny
    Allow from all
  </Directory>
  Alias /static /var/www/vicpimakers-flaskapachedemo/vicpimakers-flaskapachedemo/static
   <Directory /var/www/vicpimakers-flaskapachedemo/vicpimakers-flaskapachedemo/static/>
    Order allow,deny
    Allow from all
  </Directory>
  ErrorLog ${APACHE_LOG_DIR}/error.log
  LogLevel warn
  CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Enable the new site

    sudo a2ensite vicpimakers-flaskapachedemo

Restart Apache

    service apache2 restart

