Installation
------------

Please visit http://gleezcms.org/guide/gleez/gleez.introduction/ for
the most up-to-date version of these instructions.

Instructions last updated: April 1st 2013

Requirements
------------

Gleez CMS has been tested using PHP 5.3.x and MySQL 5.x.

#### Tested PHP versions:
* > 5.2.10
* > 5.3.6
* > 5.4.3

#### Webservers:
Apache 2.2 +
Nginx 1.0 +

First-time Installation
-----------------------

 1. Download the latest version of Gleez CMS.
 2. Create a database called `gleezcms` in phpMyAdmin (or equivalent).
 3. Upload the contents of the `gleezcms` folder to your server.
 4. Files should have permissions set to 644 and folders should be set to 755,
    except...
 5. Set `/application/cache` and its sub-folders to 777
 6. Set `/application/logs` and its sub-folders to 777
 7. Set `/application/media` and its sub-folders to 777
 8. Set `/application/config` and its sub-folders to 777
 9. Set `/media` and its sub-folders to 777
 10. Go to `http://example.com/` and follow the steps
 11. When finished, change the admin password.

### Git Clone Installation

```
git clone https://github.com/gleez/cms.git gleezcms
cd gleezcms
git submodule init
git submodule update
```
Follow from step 2 of the above instructions

Setting up your site
--------------------

 1. Log into Admin and go to **Admin -> Settings**
 2. Change the settings as appropriate.
 3. Download modules from the Module Downloads, unzip and upload them to
    the `/modules/` directory.
 4. Go to **Admin -> Modules** and install the modules.
 5. Edit settings for each widget listed in the sidebar under widgets.
 6. Click the site title to view your changes.


Friendly URLS
-------------

If you want to use friendly urls, rename `htaccess` to `.htaccess`, and
edit it according to the instructions within the htaccess file if any.

Troubleshooting
---------------

If you're having trouble installing Gleez, please post your questions with as
much detail as possible in the issues Thanks.

Make sure the application/cache and application/logs directories are writable by the web server.