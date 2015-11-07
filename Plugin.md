# Médula-P

**Médula-P is a minimal starter plugin framework,** and companion for Médula-T (Starter Theme)

Custom post types & shortcodes, analytics code, extended functionality... shouldn't be part of the theme. Médula makes this easy by providing a simple starter plugin template in /plugin/.

Read the [WordPress Guidelines](https://make.wordpress.org/themes/guidelines/guidelines-plugin-territory/) for plugin development.

Setup:

1. You must choose a name for the plugin. e.g. _Myplugin_ And:

    1. Rename the plugin file and folder to the new name. e.g.:
        ```
        $ mv plugin/plugin.php plugin/myplugin.php
        $ mv plugin myplugin
        ```
    1. Update the header of the plugin file (e.g.`/myplugin/myplugin.php` with your custom data.

1. In `lib/plugin/plugin.php` uncomment the lines that activate the functionality you desire.
1. Copy or symlink the plugin folder inside the wp-content/plugins/ folder in your WordPress installation, and activate it from the Dashboard.

NOTE: You must access your assets like this:
```
wp_register_script( 'some-script', plugins_url( 'js/vendor/some-script.js', __FILE__ ) );
```