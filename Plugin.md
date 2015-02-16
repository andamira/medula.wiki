# Embedded Plugin for extended functionality

Custom post types & shortcodes shouldn't be part of the theme. Osea makes this easy by providing a simple starter plugin template in `theme/Plugin/`.

Read the [WordPress Guidelines](https://make.wordpress.org/themes/guidelines/guidelines-plugin-territory/)

## Activate the extended functionality from the theme

1. In `functions.php` section 5, uncomment the line `# include_once( 'lib/Plugin/Plugin.php' );`
1. In `lib/Plugin/Plugin.php` uncomment the lines that activate the functionality you desire.
1. In the rest of the files under `medula`


## Making it a standalone plugin

1. First you must make sure the theme is not trying to load the extended functionality. Comment again the line in `functions.php` section 5.

1. Then you must choose a name for the plugin. e.g. _Brainstem_ And:

    1. Rename the plugin file and folder to the new name. e.g.:
        ```
        $ mv Plugin/Plugin.php Plugin/brainstem.php
        $ mv Plugin brainstem
        ```
    1. Update the header of the plugin file (e.g.`/brainstem/brainstem.php` with new data.

1. Move the folder to the wp-content/plugins/ folder in WordPress, and activate it from the Dashboard.

## Path Warning

While the plugin is embedded in Medula you must load your assets like this (e.g.):
```
wp_register_script( 'some-script', get_template_directory_uri() . '/Plugin/js/vendor/some-script.js' );
```

But when you put it in the WordPress plugins folder, you must access your assets like this (e.g.):
```
wp_register_script( 'some-script', plugins_url( 'js/vendor/some-script.js', __FILE__ ) );
```
