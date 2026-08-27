## Tenet's use of value interpolation
Pushing further Mike Riethmuller's [fantastic work](https://codepen.io/collection/nLbRMZ) on type interpolation, Tenet uses JavaScript to interpolate and define a unitless CSS custom property on the root element, which we use as a ratio by which to multiply the next steps up in our font sizing stack, using `calc`.

Put more simply, out of the box, all projects built in Tenet will scale fluidly with viewport width between a minimum and a maximum font-size value, with all headings and sub text scaling up or down from this, interpolating between a minimum and a maximum type scaling ratio, with no media queries at all (aside from those in the browser-support fallback mixins).

After years of setting more or less arbitrary font size values on a per-project, per-typeface basis, using many, many media queries, the time/sanity-saving here can barely be overstated. When used with the spacing variables, your designs will scale better through a wider range of viewport widths, meaning fewer media queries. Please do take the time to learn to implement this, as it has the power to make you and your team's projects easier to work on and better for your users.

Credit to [Enric Fortin](https://github.com/enfo14) for his help with the maths involved here!

## How to set and choose font sizes
It's helpful to begin with a choice of typeface and a few paragraphs of copy, if not dummy text for the entire set of standard typographic elements. Use the line-length variable (`$ll`) to set a comfortable line-length for reading, and the unitless line-height of the golden ratio will be all you need for most typefaces in paragraph copy (feel free to edit the unitless value of the line-height variable for heading text).

Now experiment with setting the minimum and maximum font-sizes and viewport widths, using the interpolation mixin on the `:root` element in `typography.styl`, resizing the viewport to find a set of values which works for your typeface. It will be helpful to edit the breakpoint values in `breakpoints.styl` to match the minimum and maximum viewport widths that you've settled on here, finding a set of breakpoint values which can be easily parsed by humans (more on this in the section on using breakpoints).

Once you're happy with your body copy, begin editing the ratio values in `modules/type_ratio_interpolation.js` and testing to find a set of heading sizes which work for you between the full range of viewport widths (there are comments in this file to help with this). Note that once you've settled on these values, you'll need to mirror them in the `$ratio--sml` and `$ratio--lrg` variables in `typographic_variables.styl`, for use in our browser-support fallbacks. Keep the viewport range consistent too: the minimum and maximum widths in `type_ratio_interpolation.js` should match those passed to the `interpolation()` call in `typography.styl`, so that the scale ratio and the base font-size finish interpolating at the same viewport width.

Where you wish to override a `font-size` value, for example where an element should semantically be an `h2` but the design calls for a smaller `font-size`, use `display-as-heading()`, passing the step you want; in this example we'll use `display-as-heading($heading-level: 4)`. It has been argued that naming these steps by an arbitrary scale could be more useful here, for example `ratio-multiplied-two-times()`, but I find it more human-readable to think of the steps in the font-sizing stack in terms of their default link to heading levels. This may change in future.

For the finer steps of the scale which don't correspond to a heading level, there are the `fz--` functions in `browser_support_functions.styl`, such as `fz--minus-one()` for text a step smaller than body copy, and `fz--plus-two()` for a step larger.

When overriding a `font-size` value to be the same as the root `font-size`, simply use the variable `$fz--base` as the `font-size` value.

## Using spacing and distance values
One of the most time-saving aspects of this toolkit is how the interpolation of the `:root` element's `font-size` can be used to set any form of spacing value, saving you and your team from pulling static pixel values out of thin air.

The base spacing variable, `$sp`, is always the exact rendered height of a line of body text. This means that using `$sp` as a `margin-top` value of a paragraph element which has another sibling element preceding it will simply look 'right'.

Rather than declaring a variable for every fraction and multiple of that base value, we use the spacing function `sp()`, which takes a multiplier: `sp(2)` gives you double the base spacing, `sp(1/2)` gives you half of it, and `sp(4/3)` gives you one and a third. You'll find that values derived this way give `padding`/`margin` values which look good/correct, while reducing the cognitive burden of coming up with values yourself.

We've all worked on codebases which arbitrarily choose to use spacing in multiplications of `5px` or `8px`, and having to do the involved maths while remembering which numbers are used by the codebase on which you're currently working is not the type of work on which humans should be expending their effort. Using these variables also means that you can say goodbye to code like this, which is dull to write and difficult to maintain:
```stylus
padding 10px 15px
+above(2)
    padding 20px 30px
+above(4)
    padding 30px 40px
+above(6)
    padding 40px 60px
```
The replacement to this code would be something like:
```stylus
padding sp(2/3) sp(1)
```

We use these spacing values, which resolve to various values of the REM unit, to set all margins, padding, and height/width. Where appropriate, feel free to write explicit REM values instead. For example, you may have a button with `text-transform uppercase`, on which `padding sp(1/2) sp(1)` gives an uneven top and bottom padding, as the text's `line-height` makes allowances for descenders in the text. In this case, you could write something like `padding (sp(1/2) + .1rem) sp(1) (sp(1/2) - .1rem)` to resolve the issue. You may also wish to set the width of an element using `width 32rem`, or `width sp(20)`.

EM units are useful for setting fluid values based on elements which already have a REM value; for instance `box-shadow 0 0 .1em $cl--dark`.

Feel free to use static pixel units for elements which won't benefit from fluid scaling, like the `border` property.

## Using media queries
We use the excellent [Rupture](https://jescalan.github.io/rupture) Stylus library to handle our breakpoints. Please read Rupture's documentation, and the remainder of this section will assume that you're familiar with Rupture's general concepts.

In `breakpoints.styl` you'll find slices defined by viewport width; it's a good idea to add plenty of these, so that you'll have less of a need for refactoring or making exceptions mid-project. Bear in mind though that you can absolutely pass a pixel value to Rupture's mixins if need be, rather than a slice number.

We use as many breakpoints as we need without worrying about performance, as the build packs them all into as few media queries as possible. A benefit of this is that we can keep our properties together and see how they change with viewport width, like this...

```stylus
.element_name
    display flex
    flex-direction column
    +above(2)
        flex-direction row
    align-items stretch
    +above(2)
        align-items flex-start
        justify-content space-between
    width 100%
    +above(2)
        width ($sp * 20)
```
...rather than this more traditional approach:
```stylus
.element_name
    display flex
    flex-direction column
    align-items stretch
    width 100%
    +above(2)
        flex-direction row
        align-items flex-start
        justify-content space-between
        width ($sp * 20)
```
In the interest of designing mobile-first, try to stick to using the `+above()` mixin, though it's wise not to get dogmatic about this and it's fine and normal to use the other mixins.

## Using z-index
Firstly, I'd advise reading David Gilbertson's [excellent article on handling z-index tidily](https://hackernoon.com/my-approach-to-using-z-index-eca67feb079c).

We stick to using multiples of ten for setting z-index values, as humans tend to find it quite simple to think in multiples of ten. Do your best to cap the highest z-index at a value of 100; if you need to go higher than this, then you probably need to review your conceptual approach to your software's stacking context.

The mixin `pos-r()` should be used for setting `position: relative;` on elements. This adds a `z-index` of `auto`, avoiding the element unintentionally being given a stacking context. Using this mixin will help avoid elements having unexpected stacking behaviour.

It's absolutely fine to use a `z-index` of `-1` on elements when you're establishing a local stacking context.

## Using the margin-top and margin-left mixins
In the interest of making your designs more robust we have two margin mixins, `mt()` and `ml()` which add a `margin-top` or `margin-left` respectively, only if the element has another sibling element preceding it. The underlying selector here is `* + .element_name`, which is more elegant and flexible than doing the same but for `margin-bottom` or `margin-right`. This approach allow us to override this rule for more specific adjacent siblings, as you'll see with the paragraph element's rules in `typography.styl`.

These mixins save us from using something like `.element:not(:first-child){margin-top: 2rem;}`, `.element:not(:last-child){margin-bottom: 2rem;}` or ending up with a margin-top on an element that we weren't expecting. Another possible solution would be the [lobotomised owl selector](https://alistapart.com/article/axiomatic-css-and-lobotomized-owls), but designs often demand a more granular level of control over different elements' vertical spacing.

Try to use these mixins wherever you might otherwise add a `margin-top` or `margin-left` to the element itself, as you never know which elements of the design will be removed or added in future. This is part of designing a system, rather than a fixed set of views with a fixed set of elements.

## Further documentation
The [documentation for Rupture](https://jescalan.github.io/rupture) will help with understanding its powerful slicing concepts.

The [Stylus documentation](http://stylus-lang.com) is very well-written and well-designed, and worth reading and experimenting with.

Here's a handy [Emmet abbreviation cheat-sheet](https://docs.emmet.io/cheat-sheet).

A great reference to the CSS spec in general is [devdocs.io](https://devdocs.io/css).