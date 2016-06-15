Set locale if needed...  
                                                          
    export LC_ALL=C                                                                   
                                                                                   
Install dependencies...

    apt-get install build-essential gcc git-core libjpeg62-dev python-dev python-pip python-setuptools python-virtualenv zlib1g-dev lbsasl2-dev libldap2-dev libssl-dev mysql-server libapache2-mod-wsgi
                                                                                   
    sudo ln -s /usr/lib/i386-linux-gnu/libfreetype.so /usr/lib/                        
    sudo ln -s /usr/lib/i386-linux-gnu/libz.so /usr/lib/                               
    sudo ln -s /usr/lib/i386-linux-gnu/libjpeg.so /usr/lib/                       
                                                                                   
Create and activate virtualenv...
                                                             
    virtualenv spacescout
    cd spacescout
    source bin/activate                                                            

Install the django apps...

    pip install -e git+https://github.com/uw-it-aca/spotseeker_server.git@master#egg=spotseeker_server
    pip install -e git+https://github.com/uw-it-aca/spacescout_web.git@master#egg=spacescout_web

Start your django project...

    django-admin.py startproject spacescout
    cd spacescout/spacescout/

Edit the settings.py 

    vim settings.py

In DATABASES, change ENGINE to django.db.backends.sqlite3 and
change NAME to 'spacescout.db'

Set TIME_ZONE to your desired time zone.

In INSTALLED_APPS, add : 

    'oauth_provider',
    'spotseeker_server', 
    'spacescout_web',
    'south',

    cd .. 
    python manage.py syncdb
    python manage.py migrate

Run the django dev server...
    ./manage.py rumserver 0:8000