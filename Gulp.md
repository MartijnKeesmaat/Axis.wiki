 **WORK IN PROGRESS** <br>

Gulp is a streaming buildtool it automates and enhances your front-end workflow with useful tasks.

<br>

## Combined tasks

| Task | Consists of | Description |
| ------------- |-------------| ------------|
| gulp serve  | Browsersync, <br> Gulp SASS, <br> Gulp Concat | Creates a local server, compiles your sass and concats your javascript. <br> So you have to only link one file for your SCSS/JS |
| gulp deploy | CSS Prefixer, <br> CSSO, <br> JS Uglify | Cleans up your code and prepares it for multiple browsers |

<br>

## Single tasks

| Task       | Description | 
| ------------- |-------------|
| [gulp sass](https://www.npmjs.com/package/gulp-sass) | Compiles your SCSS/SASS code into a single CSS file | https://www.npmjs.com/package/gulp-sass
| [gulp autoprefixer](https://www.npmjs.com/package/gulp-autoprefixer)   | Task to parse CSS and add vendor prefixes to CSS rules using values from Can I Use. | 
| [gulp strip](https://www.npmjs.com/package/gulp-strip-comments)    | Removes comments from JSON, JavaScript, CSS, HTML, etc. | 
| [Gulp Concat](https://www.npmjs.com/package/gulp-concat)    | Concats your javascript files into one file | 
| [gulp csso](https://www.npmjs.com/package/gulp-csso) | minifies the css code of the main.css file into one line | 
| [gulp uglify](https://www.npmjs.com/package/gulp-uglify) | uglifies the js code of the main.js file into one line | 

<br>

### Future?
image resize
image minify
notify