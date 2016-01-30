## Design Choices

The file structure has been designed to be regular, simmetric, quick to navigate and easy to remember. Using:

* a simmetric directory structure inside the main trees: theme functionality, theme styling, and plugin functionality.
* brief, meaningful and recognizable filenames, starting with a unique letter when possible, allowing quick tab completion.

### Summary

* The `theme/` directory holds the templates.
* The `theme/lib/` directory holds the theme functionality. 
* The `src/` directory holds the pre-processed assets like styling (`src/sass/`), images, fonts and javascript.
* The `plugin/` directory holds the (optional) plugin functionality.

```
theme                 The Starter Theme 
    lib                   functionality library
    res                   processed resources

plugin                The Starter Plugin
    lib                   functionality library

src/                  Pre-processed Resources
    fonts 
    img   
    js    
    sass
```

### Conventions

1. Most directories under `theme/` have a `main.php` file that handles the loading of the rest of the files, at that level. The same happens under `src/sass/` with the `_main.scss` files.
1. `vendor` is used multiple times and refers to third party assets, styling or functionality.
1. The use of `(#)` in comments indicates something that is commented by default.

---

## Directory Tree

In order remain simple enough, only the most important files and directories to know about are explained here.

### `/`
```
├─ theme/          WordPress theme
├─ src/            Pre-processed resources
├─ plugin/         WordPress optional plugin
│
├─ gulpfile.js     Configuration file for Gulp
├─ .jscsrc
│
├─ bower.json      Manifest file for downloading packages with Bower
├─ vendor-dl/      Packages downloaded with Bower (js libs, css...)
├─ .bowerrc        
│
├─ package.json
├─ node_modules/
│
├─ README.md
├─ LICENSE.md
│
├─ .gitignore
```

### `theme/` (templates)
```
├─ lib/            .
├─ res/            Processed resources
├─ templates/      .
├─ 
```

### `theme/lib/` (library templates)
```
> ├─ main.php                -
  │
  ├─ comments.php            -
  ├─ entry-meta.php          -
  ├─ fonts.php               -
> ├─ head-tags.php           -
  ├─ links.php               -
> ├─ navigation.php          -
  ├─ post-not-found.php      -
  ├─ schema.php              -
> ├─ sidebars.php            -
> ├─ thumbnails.php          -
  ├─ titles.php              -
  │
  ├─ admin/
> │ ├─ main.php              -
  │ ├─ admin-bar.php         -
  │ └─ theme-customizer.php  -
  │
  ├─ vendor/
> │ ├─ main.php              -
  │ ├─ clean-fix.php
  │ ├─ toolset.php
  │ ├─ woocommerce.php
  │ └─ wpml.php
```
### `src/`
```
├─ fonts/          Webfonts you can load from /src/sass/modules/_typography.scss
│
├─ img/            All the theme images.
│
├─ js/
│  └─ main.js      Main javascript file
│
├─ sass/           
```

### `plugin/`
```
├─ plugin.php                   .
│
├─ lib/
│  ├─ analytics.php             Configure analytics tools
│  ├─ compression-caching.php
│  ├─ custom-post-tax.php
│  ├─ metaboxes.php
│  ├─ opengraph.php
│  ├─ options-page.php
|  ├─ shortcodes.php            Define your own shortcodes
│  ├─ utility.php
│  │
│  └─ vendor/
│     └─ main.php
├─ res/
│
├─ uninstall.php
├─ index.php
│
├─ README.txt                   The README file for the plugin
├─ LICENSE.txt         
```