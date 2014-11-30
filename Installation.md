The instructions below assume that you are running Ubuntu 12.04 LTS.

1. Install the Python packages and their dependencies:

        sudo apt-get install python-pip python-dev libpq-dev libjpeg8-dev
        sudo pip install -r /path/to/requirements.txt

2. Install PostgreSQL and switch to the psql user:

        sudo apt-get install postgresql
        sudo su - postgres

3. Run the following commands as the psql user and return:

        psql -c "CREATE USER twobuntu WITH PASSWORD 'PASSWORD'"
        psql -c "CREATE DATABASE twobuntu WITH OWNER twobuntu"
        exit

   Note that you will need to replace "PASSWORD" in the first command with a suitable password.

4. Install Git and clone the repository:

        sudo apt-get install git
        git clone https://github.com/2buntu/2buntu-Django-Blog.git
        cd 2buntu-Django-Blog

5. Copy `twobuntu/local_settings.py.default` to `twobuntu/local_settings.py`.

6. Open `twobuntu/local_settings.py` and insert the database connection information where indicated:

        DATABASES = {
            'default': {
                'ENGINE':   'django.db.backends.postgresql_psycopg2',
                'NAME':     'twobuntu',
                'USER':     'twobuntu',
                'PASSWORD': 'PASSWORD',
                'HOST':     'localhost',
            },
        }

   Note that you will need to replace PASSWORD with the password you chose in step 3.

7. Set a unique value for the `SECRET_KEY` setting.

8. Enable debugging by changing from `DEBUG = False` to `DEBUG = True` in `local_settings.py`.

9. Synchronize the database and perform all migrations using the following command:

        ./manage.py migrate

   If you are prompted to create a superuser, follow the prompts.

10. Launch the development server by running the following command:

        ./manage.py runserver

   Point your web browser to http://127.0.0.1:8000/

### Twitter Integration (Optional)

 1. Head over to https://apps.twitter.com and create your app. (The callback URL field can be left empty)
 
 2. Change the permissions of the app to `read and write`.
 
 [![change-perms-1](http://i.imgur.com/qt2YES8l.png)](http://i.imgur.com/qt2YES8.png)
 
 [![change-perms-2](http://i.imgur.com/DTZMBAsl.png)](http://i.imgur.com/DTZMBAs.png)
 
 3. Generate an Access Token.
 
 [![gen-access-token](http://i.imgur.com/CMbuFOql.png)](http://i.imgur.com/CMbuFOq.png)
 
 4. Copy the `API Key` and `API Secret` codes and paste them as values to the `consumer_key` and `consumer_secret` in the `TWITTER` section of `local_settings.py`
 
 5. Copy the `Access Token Key` and `Access Token Secret` codes and paste them as values to the `access_token_key` and `access_token_secret` in the `TWITTER` section of `local_settings.py`
 
 [![keys-screenshot](http://i.imgur.com/CMbuFOql.png)](http://i.imgur.com/CMbuFOq.png) 
 
 6. Save the `local_settings.py` file.