## Overview

**Medula-P** is a minimal starter plugin framework, intended for holding the extra functionality of your custom theme.

Custom post types & shortcodes, analytics code, extended functionality in general... shouldn't be part of the theme. Medula makes this easy by providing a simple starter plugin template under [`plugin/`](https://github.com/andamira/medula/tree/master/plugin).

Read the [WordPress Guidelines](https://make.wordpress.org/themes/guidelines/guidelines-plugin-territory/) for plugin development.

## Setup

1. You must choose a name for the plugin. e.g. _Myplugin_. Then:
    - Rename the plugin file and directory to the new name. e.g.:

        ```
        $ mv plugin/plugin.php plugin/myplugin.php
        $ mv plugin myplugin
        ```

    - Update the header of the plugin file (e.g.`/myplugin/myplugin.php`) with your custom data.
1. In `plugin/lib/main.php` uncomment the lines that activate the functionality you desire.
1. Edit any of the library files to customize or create the functionality you need. You can follow the instructions at the header of each file.
1. Once you are ready, deploy the plugin directory into the `wp-content/plugins/` directory inside your WordPress installation, and activate it from the Dashboard.
