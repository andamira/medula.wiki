- [/](https://github.com/andamira/medula/wiki/File-Structure#-root-folder)
- [theme/](https://github.com/andamira/medula/wiki/File-Structure#theme-folder)
    - [lib/](https://github.com/andamira/medula/wiki/File-Structure#theme-lib-folder)
- [src/](https://github.com/andamira/medula/wiki/File-Structure#src-folder)

***

## `/` root folder
```
├─ theme/          The WordPress theme folder
├─ src/            Unprocessed source files: stylesheets, javascript, images, and fonts
│
├─ node_modules/   Packages downloaded with npm
├─ package.json    Metadata file for npm. Will download Gulp dependencies to node_modules/
│
├─ vendor-dl/      Packages downloaded with Bower
├─ bower.json      Manifest file for bower. Will download the libraries to vendor-dl/
├─ .bowerrc        Configuration file for bower
├─ .bower-after    Script that runs after each bower install
│
├─ gulpfile.js     Configuration file for Gulp.
├─ .jscsrc         Configuration file for JSCS (javascript code style linter) 
│
├─ .gitignore      Specifies files to be ignored by git
│
├─ README.md       Readme file in Markdown 
├─ LICENSE.md      license file in Markdown
```

## `theme/` folder
```
├─ css/            Processed stylesheets
├─ img/            Processed images
├─ js/             Processed javascript
├─ fonts/          Included fonts
├─ 
├─ 
```

## `src/` folder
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
