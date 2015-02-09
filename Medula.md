# Médula: embedded plugin for extended functionality

Custom post types & shortcodes shouldn't be part of the theme. Osea makes this easy by providing a simple starter plugin template in `medula/`.

Read the [WordPress Guidelines](https://make.wordpress.org/themes/guidelines/guidelines-plugin-territory/)

## Activate the extended functionality from the theme

1. In `functions.php` section 5, uncomment the line `# include_once( 'lib/medula/medula.php' );`
1. In `lib/medula/medula.php` uncomment the lines that activate the functionality you desire.
1. In the rest of the files under `medula`


## Making it a standalone plugin

1. First you must make sure the theme is not trying to load the extended functionality. Comment again the line in `functions.php` section 5.

1. Then you must choose a name for the plugin. e.g. _My Plugin_ And:

    1. Rename the folder and plugin file to the new name. e.g.:

        ```
        $ mv medula/medula.php medula/my-plugin.php
        $ mv medula my-plugin
        ```
    1. Edit the header of the plugin file "medula/my-plugin.php" with the correct data.

1. Move the folder to the wp-content/plugins/ folder in WordPress, and activate it from the Dashboard.
