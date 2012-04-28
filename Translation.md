##Internationalization
Internationalization files can be found in the i18n directories. These directories can be found in system, application or modules directories. Kohana's own internationalization files can be found in the system directory. 

**Read More:** [http://blog.mixu.net/2010/11/11/kohana-3-i18n-tutorial/]
###The formats
As of version 3.0.2 the language-region format is not the only (valid) option any more.
The culture is the combination of the country and the language of the user 
~~~
<language>
en
de
es
nl
 fr
...
<language>-<region>
en-us
en-gb
nl-be
fr-be
...
<language>-<region>-<local>
zh-Hant-HK
...
<language>-<region>-<local>-<you get the idea>
~~~

###Locale setting

The default time zone is set in the bootstrap.php:
~~~
date_default_timezone_set('America/Chicago');
~~~

The default culture is 'en-us'. To change it you should add a line in the boostrap:
~~~
i18n::lang('en-gb');  // sets the language to english and the country to Great-Britain
~~~

To better understand the file structure here is a schema rather than a long text.

###File structure
~~~
  root
   +- application
   |    +- i18n
   |        +- '<language>'
   |        |   +- '<country>'.php
   |        |
   |        +- en
   |        |   +- gb.php
   |        |   +- us.php
   |        |
   |        +- de
   |        |   +- de.php
   |        |
   |        +- nl
   |        |   +- nl.php
   |        |
   |        +- fr
   |        |   +- ca.php
   |        |
   |        |   +- fr.php
   |        |
   |        +- '<language>'.php  
   |        +- de.php  
   |        +- en.php  
   |        +- fr.php   
   |        +- nl.php    
   |
   +- system
   |    +- i18n
   |        +- en.php  
   |        +- es.php   
   |        +- fr.php  
~~~  

###Setting language strings

Your translated strings are added in their own language or culture files (See [[Internationalization Settings and file structure|Settings and file structure]]) 

**File format:**

**For french speaking people all around the world**

_/application/i18n/fr.php/_
~~~
<?php defined('SYSPATH') or die('No direct script access.');

return array
(
	'French' => 'Français',
	'Hello, world!' => 'Bonjour, monde!',
); //End of application/i18n/fr.php
~~~

**For french speaking people in canada**

_/application/i18n/fr/ca.php/_
~~~
<?php defined('SYSPATH') or die('No direct script access.');

return array
(
	'Hello, world!' => 'Bonjour, Canada!',
); //End of application/i18n/fr/ca.php
~~~

###Retrieving language strings
Translated strings can be retrieved by using I18n::get()
The function will return an identical string if the given one was not found in i18n files following the current language set in Kohana.

**Example**
~~~
I18n::lang('fr');
echo I18n::get('Hello, world!');
//will outputs: Bonjour, monde!

I18n::lang('fr-ca');
echo I18n::get('Hello, world!');
//will outputs: Bonjour, Canada!

I18n::lang('fr');
echo I18n::get('Hello, myself!');
//will outputs: Hello, myself!
~~~