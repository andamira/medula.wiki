## Design

The file structure has been designed to be regular, simmetric, quick to navigate and easy to remember, by:

* choosing brief, meaningful filenames, starting with a unique letter, to benefit from tab completion.
* regularizing the directory structure and filenames between the main zones: theme functionality, theme styling, and plugin functionality. 

### Summary

* The `theme/` directory holds the templates.
* The `theme/lib/` directory holds the theme functionality. 
* The `src/` directory holds the pre-processed assets like styling (`src/sass/`), images, fonts and javascript.
* The `plugin/` directory holds the (optional) plugin functionality.

### Conventions

1. Most directories under `theme/` have a `main.php` file that handles the loading of the rest of the files, at that level. The same happens under `src/sass/` with the `_main.scss` files.
1. `vendor` is used multiple times and refers to third party assets, styling or functionality.
1. The use of `(#)` in comments indicates something that is commented by default.

---

## Directory Tree

The entries marked with > are the most important to know about at first.

### `/`
```
> ├─ theme/          The WordPress theme folder
> ├─ src/            Pre-processed resources: stylesheets, javascript, images, and fonts
> ├─ plugin/         The WordPres plugin folder
  │
> ├─ gulpfile.js     Configuration file for Gulp, where you can handle third party libraries.
  ├─ .jscsrc         Configuration file for JSCS (javascript code style linter) 
  │
> ├─ bower.json      Manifest file for bower.
  ├─ vendor-dl/      Packages downloaded with Bower
  ├─ .bowerrc        Configuration file for bower
  │
  ├─ node_modules/   Packages downloaded with npm
  ├─ package.json    Metadata file for npm. Will download Gulp dependencies to node_modules/
  │
  ├─ .gitignore      Specifies files to be ignored by git
  │
  ├─ README.md       Readme file in Markdown 
  ├─ LICENSE.md      License file in Markdown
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
├─ fonts/          The webfonts you can load from /src/sass/modules/_typography.scss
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
├─ plugin.php          The webfonts you can load from /src/sass/modules/_typography.scss
│
├─ img/            All the theme images.
│
├─ js/
│  └─ main.js      Main javascript file
│
├─ sass/         
```