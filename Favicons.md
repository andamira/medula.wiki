### Admin favicon

You can create a favicon specifically for the WordPress admin and save it as `/lib/img/favicon_adm.png`

### Upgrade the favicons version

In `lib/icons.php` section 1 you should change the value of `$favicon_version="0";` variable each time you modify any favicon file.

That's useful mainly to force a cache refresh for the browsers that don't update the cached favicon unless the link in the header has changed. [Source](http://stackoverflow.com/questions/2208933/how-do-i-force-a-favicon-refresh)

### Load Icons collections

In `lib/icons.php` section 3 you can enqueue styles for the icons collections you prefer. There are two examples using [Dashicons](https://developer.wordpress.org/resource/dashicons/) and [Font Awesome](http://fortawesome.github.io/Font-Awesome/icons/).