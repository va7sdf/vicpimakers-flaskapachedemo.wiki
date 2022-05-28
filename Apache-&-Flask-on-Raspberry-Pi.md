# Introduction

In today's presentation we will learn how to deploy a Flask application to Apache, a [WSGI](https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface) compliant web server.

## Review

See previous presentation at, https://github.com/va7sdf/vicpimakers-flaskdemos/wiki


## Installation

Install Python 3.x with PIP and virtual environment modules

    sudo apt install python3 python3-pip python3-venv

Install Apache

    sudo apt install apache2

Install mod_wsgi for Apache

    sudo apt install libapache2-mod-wsgi-py3

## Create Site

Either clone or copy your site directory to /var/www.  (I prefer the latter to make juggling the permissions easier.)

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

## Configuration



