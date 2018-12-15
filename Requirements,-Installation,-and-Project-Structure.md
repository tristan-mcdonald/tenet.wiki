## Requirements
You will need to have [node.js](https://nodejs.org) and [gulp.js](https://gulpjs.com) installed globally.

## Installation
In your terminal, `cd` into the root, then run `npm i` to install dependencies.

Once this is complete, run `gulp` to compile your template files, styles and javascript, and watch for changes.

## Project structure
Firstly, the code is well-commented throughout, so do explore the files themselves.

You will be writing your code in the `assets` and `templates` folders, with Browsersync serving from the `dist` folder.

The file `app.styl` is intended for importing your Stylus partials, and nothing else; it will get messy quickly if you use this file to add overriding remedial styles, and if you feel the need to do this then there is probably a better way to be approaching your styles.

Begin by reading through `variables.styl`, which will give you an idea of the values which are to be controlled from this file. You'll then have a knowledge of the variable names when you see them referenced throughout the codebase.

There are commented-out includes for the Stylus folders `global`, `components`, and `view-specific` in `app.styl`. Uncommenting these includes and adding files in these folders will allow you to keep your styles modular. I won't reiterate here what many other excellent people have written about the benefits of keeping your styles modular, but if you're new to the idea then I suggest reading through the theory of various naming conventions like [BEM](http://getbem.com/introduction) (you'll also find links to other naming conventions on this link).

In a similar way to Stylus includes, you should aim to keep your JavaScript to modules wherever possible, to make it easier to debug and extend your code. You'll see a couple of modules being imported, which you can copy to make your own. You can read more about using modules in the [Node documentation](https://nodejs.org/api/modules.html).

The `baseurl` variable in `gulpfile.js` should be set to your project's root, if using the [gulp-file-include](https://www.npmjs.com/package/gulp-file-include) package for templating. You can then use `@@baseurl` to reference the project's root in your templates, changing the `baseurl` variable in `gulpfile.js` and recompiling when you need to compile templates for hosting on GitHub Pages, for instance.

You'll see an example of the `gulp-file-include` templating system in the `templates` folder. You can read the [documentation](https://www.npmjs.com/package/gulp-file-include), or remove it in favour of [Django](https://www.djangoproject.com), [Vue](https://vuejs.org), [Gatsby](https://www.gatsbyjs.org) etc.