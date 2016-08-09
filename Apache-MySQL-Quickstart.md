Set locale if needed...  
                                 
    sudo locale-gen en_US.utf8     
    export LC_ALL=en_US.utf8                                                
                                                                                   
Install dependencies...

    sudo apt-get install apache2 build-essential gcc git-core libapache2-mod-wsgi libjpeg62-dev libldap2-dev libsasl2-dev libssl-dev mysql-server python-dev libmysqlclient-dev python-mysqldb python-pip python-setuptools python-virtualenv zlib1g-dev 
                                                                                   
    sudo ln -s /usr/lib/i386-linux-gnu/libfreetype.so /usr/lib/                        
    sudo ln -s /usr/lib/i386-linux-gnu/libz.so /usr/lib/                               
    sudo ln -s /usr/lib/i386-linux-gnu/libjpeg.so /usr/lib/                       
                                                                                   
Create and activate virtualenv...
                                                             
    virtualenv spacescout
    cd spacescout
    source bin/activate                                                            

Install the django apps...

Note : spacescout_web must be installed before spotseeker_server due to dependency issues.

    pip install -e git+https://github.com/uw-it-aca/spacescout_web.git@master#egg=spacescout_web
    pip install -e git+https://github.com/uw-it-aca/spotseeker_server.git@master#egg=spotseeker_server
    pip install MySQL-python

Start your django project...

    django-admin.py startproject spacescout
    cd spacescout/spacescout/

Set up mysql 

    mysql -u root -p {your_password}
    create database spaces;
    grant all on spaces.* to 'spacescout'@'localhost' identified by "{your_password}";

Edit the settings.py 

    vim settings.py

In DATABASES, change ENGINE to django.db.backends.mysql and
change NAME to 'spacescout'

Change PASSWORD to {your_password}

Set TIME_ZONE to your desired time zone.

In MIDDLEWARE_CLASSES, add:

    'mobility.middleware.DetectMobileMiddleware',
    'mobility.middleware.XMobileMiddleware',

In INSTALLED_APPS, add : 

    'django.contrib.admin',
    'templatetag_handlebars',
    'oauth_provider',
    'compressor',
    'spacescout_web',
    'spotseeker_server', 
    'south',

In STATICFILES_FINDERS, add : 

    'compressor.finders.CompressorFinder',

Add CONTEXT_PROCESSORS:

    TEMPLATE_CONTEXT_PROCESSORS = (
        'django.contrib.auth.context_processors.auth',
        'django.core.context_processors.debug',
        'django.core.context_processors.i18n',
        'django.core.context_processors.media',
        'django.core.context_processors.static',
        'django.core.context_processors.request',
        'django.contrib.messages.context_processors.messages',
        'spacescout_web.context_processors.show_ios_smart_banner',
        'spacescout_web.context_processors.less_not_compiled',   
        'spacescout_web.context_processors.is_mobile',
        'spacescout_web.context_processors.ga_tracking_id',
        'spacescout_web.context_processors.gmaps_api_key',
    )

Add SpaceScout specific settings...

    SS_LOCATIONS = {
        'seattle': {
            'NAME': 'UW Seattle',
            'CENTER_LATITUDE': '47.655003',
            'CENTER_LONGITUDE': '-122.306864',
            'ZOOM_LEVEL': '15',
        },
    }
    SS_DEFAULT_LOCATION = 'seattle'
    SS_WEB_SERVER_HOST = 'http://localhost:8000'
    SS_BUILDING_CLUSTERING_ZOOM_LEVELS = [15, 16, 17]
    SS_DISTANCE_CLUSTERING_RATIO = .04
    COMPRESS_ENABLES = False
    COMPRESS_PRECOMPILERS = ()
    SPOTSEEKER_AUTH_MODULE = 'spotseeker_server.auth.oauth'
    #SPOTSEEKER_AUTH_MODULE = 'spotseeker_server.auth.all_ok'
    JSON_PRETTY_PRINT = False

Copy the following into your spacescout/urls.py:

    from django.conf.urls import patterns, include, url 
    from oauth_provider.views import request_token, user_authorization, access_token
    from django.views.decorators.cache import never_cache

    from django.contrib import admin
    admin.autodiscover()
    urlpatterns = patterns('',
        url(r'^api/', include('spotseeker_server.urls')),
        url(r'^oauth/request_token/$',    never_cache(request_token),      name='oauth_request_token'),
        url(r'^oauth/authorize/$',        never_cache(user_authorization), name='oauth_user_authorization'),
        url(r'^oauth/access_token/$',     never_cache(access_token),       name='oauth_access_token'),
        (r'^django_admin/', include(admin.site.urls)),
        url(r'^', include('spacescout_web.urls')),
    )

Save your changes and exit, and then sync the database and migrate...

    cd .. 
    python manage.py syncdb
    python manage.py migrate

Generate some demo spaces...
    python manage.py create_sample_spots

Create a consumer for OAuth **(for the time being, skip this step)**:

    python manage.py create_consumer

Then, save your key and secret and add them to settings.py under : 

    SS_WEB_OAUTH_KEY = ''
    SS_WEB_OAUTH_SECRET = ''

Run the django dev server...
    ./manage.py rumserver 0:8000

Create apache config in /etc/apache2/sites-available/spacescout.conf:

    WSGIScriptAlias / /home/vagrant/spacescout/ssproj/ssproj/wsgi.py
    WSGIPythonPath /home/vagrant/spacescout/ssproj/ssproj
    WSGIPythonPath /home/vagrant/spacescout/ssproj/lib/python2.7/site-packages

    <Directory /home/vagrant/spacescout/ssproj/ssproj>
    <Files wsgi.py>
    Order deny,allow
    Allow from all
    </Files>
    </Directory>