## Requirements
You will need [Node.js](https://nodejs.org) installed. Everything else is a local dependency, so there's nothing to install globally.

## Installation
Tenet's build tooling lives in `source/build_tools/user_interface`. In your terminal, `cd` into that folder and install the dependencies:

```bash
cd source/build_tools/user_interface
npm install
```

Once that's complete, run `npm run develop` to compile your styles, JavaScript and images, and watch for changes as you work. When you're ready to ship, `npm run build` produces an optimised production build in `distribution/assets`. The full list of scripts (linting, testing, and so on) is documented in the project's `README.md`.

The build derives all of its paths automatically, so for the default layout there's nothing to configure. If your project's structure differs from the one below, you can override the paths in `source/build_tools/user_interface/build_modules/config.js`.

## Project structure
Firstly, the code is well-commented throughout, so do explore the files themselves.

You'll write your code under `source/assets`, and the build compiles it to `distribution/assets`:

```
source/
    assets/
        stylus/    ← your styles (app.styl plus the partials/ tree)
        js/        ← your JavaScript (app.js plus modules/)
        images/    ← source images, optimised on build
    build_tools/
        user_interface/    ← the Node build tooling; run npm commands from here
distribution/
    assets/    ← compiled, minified output (css/, js/, images/)
```

The file `app.styl` is intended for importing your Stylus partials, and nothing else; it will get messy quickly if you use this file to add overriding remedial styles, and if you feel the need to do this then there is probably a better way to be approaching your styles.

The imports in `app.styl` establish the order in which your code compiles, which matters in Stylus — variables and functions must be defined before the partials that use them. Any file whose name begins with an underscore is skipped by the import globs, which is handy for work-in-progress partials. Components are opt-in by design: rather than shipping styles you don't use, you add each component's partial to the imports as you need it.

Begin by reading through the partials in `partials/critical_and_global/variables/`. The file `variables.styl` simply imports the others in order; the values you'll actually tune live alongside it in `typographic_variables.styl`, `spacing_variables.styl`, `colour_variables.styl`, `breakpoints.styl` and friends. Knowing these variable names first will make them easy to recognise when you see them referenced throughout the codebase.

In a similar way to Stylus partials, you should aim to keep your JavaScript in modules wherever possible, to make it easier to debug and extend your code. You'll see a couple of modules being imported in `source/assets/js`, which you can copy to make your own. You can read more about using modules in the [Node documentation](https://nodejs.org/api/modules.html).

Tenet concerns itself with styles and JavaScript only, and takes no view on how you render your markup; use whatever handles the business logic of your project, be that [Django](https://www.djangoproject.com), [Vue](https://vuejs.org), [Hugo](https://gohugo.io) or anything else. The intention is to encourage integration with your chosen tool as early as possible.

Keeping your styles modular is central to working comfortably in Tenet. I won't reiterate here what many other excellent people have written about the benefits of this, but if you're new to the idea then I suggest reading through the theory of naming conventions like [BEM](http://getbem.com/introduction) (you'll also find links to other naming conventions there), and the [Theory and Methodology](https://github.com/tristan-mcdonald/tenet/wiki/Theory-and-Methodology) page describes the modified BEM naming that Tenet uses.
