Gleez CMS
==========
Version: 0.9.8
Released: 2012

Installation
------------

Please visit http://gleezcms.org/guide/gleez/gleez.introduction/ for
the most up-to-date version of these instructions.

Instructions last updated: April 28th 2012

Requirements
------------

Gleez CMS has been tested using PHP 5.3.x and MySQL 5.x.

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
 8. Go to `http://example.com/` and follow the steps
 9. When finished, change the admin password.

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