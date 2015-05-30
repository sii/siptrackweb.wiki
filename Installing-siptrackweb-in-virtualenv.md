# How to install siptrackd in virtualenv

This guide assumes you have a user called siptrack, and a group called virtualenv. This guide is confirmed on Fedora 22 and CentOS 7. 

## Setup virtualenv

    sudo mkdir -p /var/venv
    sudo virtualenv /var/venv/siptrack
    sudo chown -R siptrack:virtualenv /var/venv/siptrack

Join yourself to virtualenv for ease of administration. 

Enter virtualenv.

    . /var/venv/siptrack/bin/activate

Install dependencies in virtualenv.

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

## Configure siptrackd

Here is an example systemd unit for siptrackd. 

    [Unit]
    Description=Siptrackd - Inventory management backend server
    ConditionPathExists=/var/opt/siptrack/siptrackd
    After=network.target
    
    [Service]
    Type=simple
    User=stemid
    Group=virtualenv
    EnvironmentFile=/etc/sysconfig/siptrackd
    ExecStart=/bin/bash -c "source $VENVDIR/bin/activate; $VENVDIR/bin/siptrackd --debug-logging -l - -b stsqlite -s /tmp/st.db --searcher=whoosh --searcher-args=/tmp/st-whoosh"
    SyslogIdentifier=siptrackd
    
    [Install]
    WantedBy=multi-user.target

Make sure to also create the EnvironmentFile /etc/sysconfig/siptrackd with the virtualenv path. 

    VENVDIR=/var/venv/siptrack

Enable and start in systemd. 

    sudo systemctl daemon-reload
    sudo systemctl enable siptrackd
    sudo systemctl start siptrackd

## Configure siptrackweb

    sudo mkdir /var/www/siptrackweb
    sudo chown -R siptrack:siptrack /var/www/siptrackweb
    cd /var/www/siptrackweb
    django-admin startproject stweb

Open the file /var/www/siptrackweb/stweb/stweb/settings.py and edit the following values. 



## Install supervisord and gunicorn

Install supervisord using OS packages. 

    sudo yum install supervisor

Install gunicorn in virtualenv. 

    pip install gunicorn

Enable and start supervisor service in OS. 

    sudo systemctl enable supervisor
    sudo systemctl start supervisor

## Configure gunicorn in supervisor

Create the file ``/etc/supervisor.d/gunicorn.ini``. 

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

Start gunicorn. 

    sudo supervisorctl start gunicorn

## Configure nginx

Here is a sample nginx configuration. 

    server {
      listen 80;
      server_name siptrack.localhost;
    
      location / {
        add_header X-Clacks-Overhead "GNU Terry Pratchett";
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;
    
        # if using ssl set this
        # proxy_set_header X-Forwarded-Proto https;
    
        if (!-f $request_filename) {
          proxy_pass http://localhost:8080;
          break;
        }
      }
    }

### SELinux

Enable httpd service to connect to the backend. 

    sudo setsebool -P httpd_can_network_connect=on