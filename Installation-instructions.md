# Installation instructions for Dreamhost shared hosting webserver

These instructions are specific to installing Bauteilsortiment on a Dreamhost shared service account.
The Dreamhost specifics however are mostly in regards to the chapters [Create website](#create-website), [Login to the server](#login-to-the-server), [Create a MySQL database](#create-a-mysql-database), and [Setup pasenger](#setup-pasenger). The rest of the instructions should be applicable to other scenarios as well.

## Create website

1. Navigate to the [manage websites](https://panel.dreamhost.com/index.cgi?tree=domain.dashboard#!/list-view) section and add a new fully hosted website (bts.example.com).
2. Change the password of the shell-user, so you can access that webspace via SSH. Enable shell login for that user.
3. Add SSL using let's encrypt to the domain.
4. Go to the websites management page, scroll down to the bottom, and change the path. Add "/public" to the end of the existing path. Without this passenger won't work.
5. While you're already there, enable "Passenger (Ruby/NodeJS/Python apps only)" in the "Web Options" section.

## Login to the server

You should be able to login:

```shell
ssh user_id@bts.example.com
```

You could also add your ssh key using this command:

```shell
ssh-copy-id user_id@bts.example.com
```

This way, you could login to the account without typing in your password all the time.

## Create a MySQL database

[Create a new MySQL database](https://panel.dreamhost.com/index.cgi?tree=advanced.mysql) and be sure to select the option to create a new intial user for it.

Dreamhost will show you how to access the database remotely. It will be something like this:

```shell
mysql -u btsdev_admin -p -h mysql.example.com btsdev_example_com
```

At this point you should create an additional use for django to be able to access the database. You can do so on the dreamhost panel.

## Install a custom version of python

Follow the [instructions for installing a custom version of python3](https://help.dreamhost.com/hc/en-us/articles/115000702772-Installing-a-custom-version-of-Python-3).

**Note:** If you follow the instructions, your version of python will be installed  in `~/opt/python-3.11.5` or whatever version you installed (be sure to use the newest one supported by django). We recommend adding a directory symlink `~/opt/Python3.11` which points to that installation. This way, you can easily update python to a newer release without having to update your django config.

As the version of python present on the dreamhost servers tends to be very outdated, be sure to install your own version as instructed.

## Create a python virtual environment

If you've followed the steps closely so far, you should have a folder `~/btsdev.example.com/` (or whatever domain you chose). This folder should contain a folder named `public`. If the public folder does not exist, ensure that you've added `/public/` to the website's path, as instructed above.

## Install Bauteilsortiment

Clone this repo into the folder `~/btsdev.example.com/Bauteilsortiment/` and cd into that folder.

In there, run `pip install -r requirements.txt --upgrade` to install all the required python libraries.

## Initial configuration

Copy `bauteilsortiment/settings.py.example` to `bauteilsortiment/settings.py` and edit it to your liking.

 Most important things to change:

 * SECRET_KEY
 * DEBUG
 * ALLOWED_HOSTS
 * DATABASES
 * TIME_ZONE
 * STATIC_ROOT

If you want to be able to import components directly from DigiKey you also need to set these two values:

 * DIGIKEY_CLIENT_ID
 * DIGIKEY_CLIENT_SECRET

## Initialize the database

You could initialize the database by running

```shell
python manage.py migrate
```

Instead you could also export the database of another existing installation

```shell
python manage.py dumpdata >data.json
```

and import it on this instance with

```shell
python manage.py loaddata data.json
```

## Create a superuser

```shell
python manage.py createsuperuser
```

## Setup pasenger

Copy `passenger_wsgi.py.example` to `../passenger_wsgi.py` and edit the required settings, especially `INTERP`. Be sure to also update the `sys.path.insert` lines to contain your specific python version.

## Create the tmp directory and restart passenger

Create the directory `~/btsdev.example.com/tmp` and run `touch ~/btsdev.example.com/restart.txt` to restart passenger.

## The first test

You should now be able to open your website in a browser and be geeted with the overview page. It will look odd though as you need to collect the static files.

## Collect static files

Run `python manage.py collectstatic` to copy the static files to a folder from which they can be served.