# Contents

* Installation
* General Configuration
* Component Items
* IP Firewall
* Input/Output Filters
* Filter Maintenance Page
* Event Logs

# Installation

The easiest way to install, both the component and the plugin, is by going to **Extensions** -> **Manage** -> **Install From URL** -> <https://github.com/pfire/jhackguard/raw/master/pkg_jhackguard.zip>. This github.com link will always point to the very latest stable version of both items, bundled in one zip package file. 

Alternatively, if you have the file downloaded locally, you can also use the '**Upload Package File**' tab at the installation page. 

The actual procedure is the standard one for Joomla extensions installation. There are no custom or additional steps required, whatsoever.

# General Configuration

Once the installation is completed, there would be two new items in the Joomla installation: a component and a plugin, called com_jHackGuard and plg_jhackguard respectively. All the configurable and editable options are located in the component, while the plugin page is completely empty.

The more general config items (those that cannot fit in any of the component menus) can be found by going to System -> Global Configuration -> JHackGuard (from the list on the left). You should end in a page similar to the one shown here:

![General Configuration](http://siteground182.com/~valtest4/images/globalconfiguration.png)

Each of the configuration options available on that page are explained below:

**Enable JHackGuard** - This turns On/Off the entire jHackGuard extension. The configuration options would still be available, but the plugin itself will not run and it will take absolutely no actions.

**Log Level** - How verbose the logging system would be. Selecting __None__ will cause the plugin to stop all logging of events, which is not recommended. The __standard__ option is the default one and will log only important incidents. The __debug__ option should be used only when debugging is needed, since it will add a lot of information for each individual visit to the website.

**Log Rotation** - All logs are saved in a table in the Joomla database. Over time, this table will grow bigger. To avoid any issues with the size of the table, there is an option to remove older entries. Set this option to the number of days you wish to keep log entries for.

**Admin keyword Options** -- If enabled, this option would hide your administrator folder. In order to access your admin folder, you will need to add the special keyword to the end of the URL. For example, if your secret keyword is 'secret' you should use http://www.yourdomain.com/administrator/index.php?secret to access your administrator folder.

**Whitelisted Groups** -- This option allows you to whitelist certain user groups from being filtered through the jHackGuard plugin. It is recommended to add the SuperUser group, but avoid adding Guest/Registered groups to this list, as this would eliminate all the protection jHackGuard has to offer. 

**Enable/Disable Uploads** -- This will, respectively, enable or disable file uploads. If disabled, all files uploaded to your Joomla will be automatically removed before they can be used by the script. This is useful in situations when you are not making any changes to the website and would like to prevent anyone from uploading files to your hosting account.

**Scan Uploaded Files** -- Should we scan the files using a simple malicious code scanner. If enabled, all files will be scanned using the bundled malicious code scanner script.

**Scan using CYMRU Database** -- Same as above, but instead of using the bundled script, jHackGuard will calculate the hash of the uploaded file and run it through [Cymru Malware Hash Registry](http://www.team-cymru.org/MHR.html) using a DNS query.

**Permissions** -- The standard Joomla permissions configuration options. Allows you to limit the view/edit/create features for each individual component item.

# Component Items

Once installed, jHackGuard will create a component menu item, as shown below:

![Menu Item](http://siteground182.com/~valtest4/images/componentview.png)

The menu contains sub-links to each individual item jHackGuard has to offer. The same links are also available within each individual page, on the top-left side, just below the controls bar for easy access.

# IP Firewall

As the name suggests, this is an IP address based firewall. It allows you to create, edit and remove IP address based whitelist/blacklist rules. Each rule contains a single IP address, an optional expiration time and a rule type being either whitelist (to make the IP address whitelisted) or blacklist (to blacklist it).

All items will be added in an ordered table showing all the details from above and the user who created the record:

![Firewall](http://siteground182.com/~valtest4/images/ipfirewall.png)

# Input Filters

The input filters are the main level of protection jHackGuard offers. Each input filter is ran through the input data every time a page is requested and if there is a match, the appropriate action is taken (e.g. the malicious code is stripped from the input array, the visitor is redirected to a specific page, etc.)

All filters are listed in a table and can be enabled, disabled or (if you are feeling adventurous) modified individually. Essentially, a filter is a chunk of pure PHP code, hooked to the Joomla execution and provided that you have sufficient PHP knowledge, it would be rather easy to modify the filters to match your own website needs or to create new filters. By default, jHackGuard comes with several pre-installed filters which are published in such a way that they would rarely require any modifications. Yet, if you believe there is an issue with any of the filters, don't hesitate to drop me a mail at val-at-siteground.com.

# Output Filters

Much like input filters, the output filters would be ran against the output of the Joomla and replace all occurrences of a certain text with a predefined value. For example, you can easily replace all occurrences of the word Joomla with WordPress using an output filter or add additional data dynamically (by replacing the closing html tag) to all pages of your application. 

Generally speaking, the output filters will not add any additional security to your website, but are still a very useful tool, which allows you to control the data is being pushed to your visitors.

# Filter Maintenance page

The filter maintenance page provides you with the means to control the state (cache, update, sync, etc) of all available filters. There are three action buttons on the page:

![Filter Maintenance](http://siteground182.com/~valtest4/images/filtermaintenance.png)

**Rebuild Rules Cache** is used, as the name suggests, to rebuild the currently compiled and cached items. Each individual filter is being executed each time a page is requested, which eventually requires certain time and server resources. In order to optimize the procedure and to reduce both the time and the resource usage of the filters, they need to be pre-compiled. Every time there is a new filter or an existing one has been modified, jHackGuard will remind you that the filters cache will need to be rebuilt.

**Update rules from JHackGuard.com** button is used to synchronize and update the filters with their most recent versions available at (http://www.jhackguard.com). Updating the filters will automatically recompile the filters cache.

**Revert to factory defaults** button will delete all your current filters and then do an update from (http://www.jhackguard.com). Doing so will also recompile the filters cache.

# Event Logs

This page contains all the recent incident logs. Each individual entry shows the severity of the incident, the visitors IP address, a detailed explanation on what exactly happened and the exact time at which the incident occurred. The severity threshold and the log rotation options are defined in the component config page, as described in the **General Configuration** section above.