# Contents

* Installation
* General Configuration
* Component Items
* IP Firewall
* Input/Output Filters
* Filter Maintenance Page
* Event Logs

# Installation

The easiest way to install, both the component and the plugin, is by going to **Extensions** -> **Manage** -> **Install From URL** -> <https://github.com/pfire/jhackguard/raw/master/pkg_jhackguard.zip>. The github.com link will always contain the very latest stable version of both items bundled in one zip package file. 

Alternatively, if you have the file downloaded locally, you can also use the '**Upload Package File**' tab at the installation page. 

The actual installation is the standard extension installation for Joomla. There are no custom or additional steps required.

# General Configuration

Once the installation is completed, there would be two new items in the Joomla installation: a component and a plugin, called com_jHackGuard and plg_jhackguard respectively. All the configurable and editable options are located in the component, while the plugin page is completely empty.

The more general config items (those that cannot fit in any of the component menus) can be found by going to System -> Global Configuration -> JHackGuard (from the list on the left). You should end in a page similar to the one shown here

![General Configuration](http://siteground182.com/~valtest4/images/globalconfiguration.png)

Each of the configuration options available on that page are explained below:

**Enable JHackGuard** - This turns On/Off the entire jHackGuard extension. The configuration options would still be available, but the plugin itself will not run and it will take no actions whatsoever.

**Log Level** - How verbose the logging system would be. Selecting __None__ will cause the plugin to stop all logging all events, which is not recommended. The __standard__ option is the default one and will log only important items. The __debug__ option should be used only when debugging is required, since it will add a lot of information for each individual visit to the website.

**Log Rotation** - All logs are saved in a table in the Joomla database. Over time, this table will grow bigger. To avoid any issues with the size of the table, there is an option to remove older entries. Set this option to the number of days you wish to keep log entries for.

**Admin keyword Options** -- If enabled, this option would hide your administrator folder. In order to access your admin folder, you will need to add the special keyword to the end of the URL. For example, if your secret keyword is 'secret' you should use http://www.yourdomain.com/administrator/index.php?secret to access your administrator folder.

**Whitelisted Groups** -- This option allows you to whitelist certain user groups from being filtered through the jHackGuard plugin. It is recommended to add the SuperUser group, but avoid adding Guest/Registered groups to this list, as this would eliminate all the protection jHackGuard has to offer. 