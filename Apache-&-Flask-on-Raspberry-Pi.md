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

## Configuration

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt


