# Make a plugin for the extended functionality

Custom post types & shortcodes shouldn't be part of the theme. Osea makes this easy by providing a plugin template in `lib/plugin`.

Read the Wordpress guidelines:
https://make.wordpress.org/themes/guidelines/guidelines-plugin-territory/



From the theme root, move the template plugin folder to the Wordpress plugin folder, giving it the name you want. e.g:

```
$ mv lib/plugin ../../plugins/osea-plugin
```

Then, make sure all lines under