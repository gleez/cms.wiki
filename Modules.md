## For Module Developers


### Gleez provides an easy way to create modules

Below is a simple example of a Gleez Slider Installer that provides the installation, uninstallation, activation and deactivation of the Gleez Slider Module. Contents of the class is limited only by your imagination. Necessarily only one thing - the exact name of methods. For more information go to Gleez Module API.

```php
<?php defined('SYSPATH') OR die('No direct access allowed.');
/**
 * Slider Installer
 *
 * @package    Slider\Installer
 * @author     Sergey Yakovlev - Gleez
 * @copyright  (c) 2011-2013 Gleez Technologies
 * @license    http://gleezcms.org/license Gleez CMS License
 */
class Slider_Installer extends Slider {

	/**
	 * Install a module
	 *
	 * @uses    DB::insert
	 * @uses    DB::query
	 * @uses    Module::set_version
	 * @uses    Message::critical
	 * @uses    Cache::instance
	 * @see     Module::install
	 * @throws  Kohana_Exception
	 */
	public static function install()
	{
		try
		{
			// Create the tables
			DB::query(NULL,
				"CREATE TABLE `slider` (
					`id` int(10) unsigned NOT NULL AUTO_INCREMENT,
					`title` varchar(60) NOT NULL,
					`subtitle` varchar(255) DEFAULT NULL,
					`src` varchar(255) DEFAULT NULL,
					`status` tinyint(1) UNSIGNED DEFAULT 0,
					PRIMARY KEY (`id`),
					UNIQUE KEY `src` (`src`)
				) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci;"
			)
			->execute();

			try
			{
				$query = DB::insert('menus', array('title', 'name', 'descp', 'image', 'url', 'params', 'active', 'pid', 'lft', 'rgt', 'lvl', 'scp'))
					->values(array('Slider', 'slider', '', 'icon-picture', 'admin/slider', NULL, 1, 2, 25, 26, 2, 2));

				// Insert menu item
				DB::query(Database::INSERT, $query)->execute();

				// Delete menu cache
				Cache::instance('menus')->delete_all();
			}
			catch (Exception $e)
			{
				Message::critical($e->getMessage());
			}

            // Create Widget
            self::_install_widget();

			// Set module version
			Module::set_version('slider', Slider::VERSION);
		}
		catch (Exception $e)
		{
			Message::critical($e->getMessage());
		}
	}

	/**
	 * Uninstall a deactivated module.
	 *
	 * @uses  DB::delete
	 * @uses  Message::critical
	 * @see   Module::uninstall
	 */
	public static function uninstall()
	{
		try
		{
			DB::delete('slider')->execute();
		}
		catch (Database_Exception $e)
		{
			Message::critical($e->getMessage());
		}
	}

	/**
	 * Activate module
	 *
	 * @uses    DB::update
	 * @uses    DB::query
	 * @uses    Cache::instance
	 * @uses    Message::critical
	 * @see     Module::activate
	 * @throws  Kohana_Exception
	 */
	public static function activate()
	{
		$query = DB::update('menus')->set(array('active' => 1))->where('name', '=', 'slider');

		try
		{
			// Enable menu item
			DB::query(Database::UPDATE, $query)->execute();

			// Delete menu cache
			Cache::instance('menus')->delete_all();
		}
		catch (Database_Exception $e)
		{
			Message::critical($e->getMessage());
		}
	}

	/**
	 * Deactivate module
	 *
	 * @uses    DB::update
	 * @uses    DB::query
	 * @uses    Cache::instance
	 * @uses    Message::critical
	 * @see     Module::deactivate
	 */
	public static function deactivate()
	{
		$query = DB::update('menus')->set(array('active' => 0))->where('name', '=', 'slider');

		try
		{
			// Disable menu item
			DB::query(Database::UPDATE, $query)->execute();

			// Delete menu cache
			Cache::instance('menus')->delete_all();
		}
		catch (Database_Exception $e)
		{
			Message::critical($e->getMessage());
		}
	}

    /**
     * Install widget
     */
    protected static function _install_widget ()
    {
        $widget = ORM::factory('widget');

        // Widget name
        $widget->name = 'slider/show';

        $widget->title = 'Slider';
        $widget->module = 'slider';

        try
        {
            $widget->save();
            Kohana::$log->add(LOG::NOTICE, 'Slider Widget installation was successful');
        }
        catch (ORM_Validation_Exception $e)
        {
            Message::error(__('An error occurred while creating Slider Widget. Message: :msg',
                array(':msg' => $e->getMessage()))
            );
            Kohana::$log->add(LOG::ERROR, 'An error occurred while creating Slider Widget');

            return;
        }
    }
}

```