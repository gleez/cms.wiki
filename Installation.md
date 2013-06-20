### Installation

Please visit [Gleez Introduction Page](http://gleezcms.org/guide/gleez/gleez.introduction) for
the most up-to-date version of these instructions.

### Requirements

Gleez CMS has been tested using PHP 5.3.x and MySQL 5.x.

#### Tested PHP versions:
* 5.2.10 or higher
* 5.3.7  or higher
* 5.4.3  or higher

#### Web servers:
* Apache 2.2 or higher
* Nginx 1.0 or higher

#### MySQL servers:
* MySQL 5.1
* MySQL 5.5

#### Recommended:
* PHP 5.4 +
* MySQL 5.5 +

#### Required components
* [Iconv Extension](http://php.net/iconv)
* [Character Type (CTYPE) Extension](http://php.net/ctype)

#### High Performance:
* [APC cache](http://pecl.php.net/package/APC)
* [Memcached](http://memcached.org/)
* [Varnish](https://www.varnish-cache.org/)
* [Pagespeed](https://developers.google.com/speed/docs/mod_pagespeed/download)

### First-time Installation

1. Download the [latest version](https://github.com/gleez/cms/archive/master.zip) of Gleez CMS.
2. Upload the contents of the `gleezcms` folder to your server.
3. Create a database called `gleezcms` in [phpMyAdmin](http://www.phpmyadmin.net/), [Adminer](http://www.adminer.org/) or equivalent.
4. <u>If your operating system is based on access rights, such as Linux or UNIX</u>
  * Files should have permissions set to 644 and folders should be set to 755, except...
  * Set `/application/cache` and its sub-folders to 777
  * Set `/application/logs` and its sub-folders to 777
  * Set `/application/media` and its sub-folders to 777
  * Set `/application/config` and its sub-folders to 777
  * Set `/media` and its sub-folders to 777
  * For example you can execute immediately after Gleez installation this commands:
     * `cd path_to_the_your_installed_gleez_dir\application`
     * `find -type d -exec chmod -R a=rwx {} \;`
     * `cd .. && chmod a=rwx media`
5. Go to `http://your_site_name/` and follow the Gleez Installer steps
6. When finished, change the admin password


### Git Clone Installation

```sh
git clone https://github.com/gleez/cms.git gleezcms
cd gleezcms
git submodule update --init --recursive
```
Follow from step 3 of the above instructions

### Putting Gleez in a subfolder

If Gleez is not in the root of the server we need to change some files.  Lets say we are putting gleez in a subfolder called "subfolder"

In **.htaccess**

    RewriteBase /
    -- change to --
    RewriteBase /subfolder
  
and

    RewriteRule ^(.*)index.php$ /$1 [R=301,L]
    -- change to --
    RewriteRule ^(.*)index.php$ /subfolder/$1 [R=301,L]

In **application/bootstrap.php**
   
    'base_url'   => '/',
    -- change to --
    'base_url'   => 'http://example.com/subfolder/',

Please use full aboslute url in base_url when running in subfolder is mandatory.

### Friendly URLs

If you want to use friendly urls and Apache HTTP Server, use `.htaccess` file, and
edit it according to the instructions within the htaccess file if any.

### Setting up your site

 1. Log into Admin and go to **Admin -> Settings**
 2. Change the settings as appropriate.
 3. Download modules from the Module Downloads, unzip and upload them to
    the `/modules/` directory.
 4. Go to **Admin -> Modules** and install the modules.
 5. Edit settings for each widget listed in the sidebar under widgets.
 6. Click the site title to view your changes.

### Troubleshooting

If you're having trouble installing Gleez, please post your questions with as
much detail as possible in the issues Thanks.

Make sure the `application/cache` and `application/logs` directories are writable by the web server.

### Tips and Tricks

#### Cookie salt

For setting the cookie salt Gleez by default uses file `config/cookie.php`. Also, you can override it at any time in `bootstrap.php`:

```php
<?php
...

/**
 * Enable modules. Modules are referenced by a relative or absolute path.
 */
Kohana::modules(array(
    'user'       => MODPATH.'user',      // User and group Administration
    'database'   => MODPATH.'database',  // Database access
    'image'      => MODPATH.'image',     // Image manipulation
    'captcha'    => MODPATH.'captcha',   // Captcha implementation
    'userguide'  => MODPATH.'userguide', // User guide and API documentation
));

/**
 * Define a salt for the `Cookie` class.
 */
Cookie::$salt = [really-long-cookie-salt-here]

...
```