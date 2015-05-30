# How to install siptrackd in virtualenv

This guide assumes you have a user called siptrack, and a group called virtualenv. This guide is confirmed on Fedora 22 and CentOS 7. 

## Setup virtualenv

    sudo mkdir -p /var/venv
    sudo virtualenv /var/venv/siptrack
    sudo chown -R siptrack:virtualenv /var/venv/siptrack

Join yourself to virtualenv for ease of administration. 

## Enter virtualenv

    . /var/venv/siptrack/bin/activate

## Install dependencies in virtualenv

    pip install Twisted pyOpenSSL python-ldap

## Install siptrackd and siptrackweb

Clone git repos.

    git clone https://github.com/sii/siptrackd.git
    git clone https://github.com/sii/siptrackweb.git

Enter the cloned git repository and install. 

    cd siptrackd
    python setup.py install

    cd siptrackweb
    python setup.py install

## Install stweb project

    sudo mkdir /var/www/siptrackweb
    sudo chown -R siptrack:siptrack /var/www/siptrackweb
    cd /var/www/siptrackweb
    django-admin startproject stweb

## Install supervisord and gunicorn

Install supervisord using OS packages. 

    sudo yum install supervisor

Install gunicorn in virtualenv. 

    pip install gunicorn

Enable supervisor service in OS. 

    sudo systemctl enable supervisor

Configure gunicorn in supervisor. Create the file ``/etc/supervisor.d/gunicorn.ini``. 

    [program:gunicorn]
    command=/var/venv/siptrack/bin/gunicorn stweb.wsgi --workers 3 --log-level DEBUG --bind :8080
    directory=/var/www/siptrackweb/stweb
    pythonpath=/var/venv/siptrack/lib/python2.7/site-packages
    user=siptrack
    group=virtualenv
    umask=002
    autostart=true
    autorestart=true
    stdout_logfile=/var/log/gunicorn.log
    loglevel=debug
    redirect_stderr=true
    stopsignal=QUIT
    environment=PATH=/var/venv/siptrack/bin