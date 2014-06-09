# Plugin for the extended functionality

Custom post types & shortcodes shouldn't be part of the theme. Osea makes this easy by providing a plugin template in `lib/plugin`.

Read the Wordpress guidelines:
https://make.wordpress.org/themes/guidelines/guidelines-plugin-territory/

## Activating the extended functionality

1. In `functions.php` uncomment the line ...
2. In `lib/plugin/plugin-template.php` uncomment the lines that activate the functionality you want to add.


## Making it a standalone plugin

1. First, you must choose a name for the plugin. e.g. _Osea Final Plugin_
1. Rename the plugin template php file to the new name. e.g.:

    `$ mv lib/plugin/plugin-template.php lib/plugin/osea-final-plugin.php`.

    And rename the folder `lib/plugin/` to the new name also. e.g.:

    `$ mv lib/plugin lib/osea-final-plugin`
1. ...

Then, make sure all lines under