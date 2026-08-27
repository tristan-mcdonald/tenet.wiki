## Theory and methodology
This section will be rather long, so feel free to skip to the more [practical documentation](https://github.com/tristan-mcdonald/tenet/wiki/Practical-Documentation) if you like, though you'll then be missing out on much of what Tenet has to offer.

### A note on speed of work and time-saving
Many of the decisions here have been made with time-saving in mind, and I'd like to clarify why I consider saving time to be of such value.

There are obvious business considerations here; carrying out more work of the same (or better) quality than you're currently able to allows your business to make more money over time. However the main reason that I value saving time on tasks which a computer could do better than a human is helping you to maintain your focus.

There is a cognitive burden in designing in code; to reduce double-lifting you'll aim to be producing production-ready code from the start, while maintaining the context of your client's (and with a little luck their users') design considerations, as well as thinking ahead to your project's backend implementation, _and_ remembering what needs to be removed or refactored when designs need to change.

Where a decision may _only_ save tens of key presses per day, the real value comes from reducing context-switching and focus-breaking. The longer it takes for me to select a BEM classname, for example, the more likely it is that I will lose my higher-level train of thought.

As an example, Tenet advises using single underscores where the BEM naming system usually uses single hyphens, allowing most classnames to be selected with a single keypress, rather than having to hold ctrl/cmd while looking at the classname and pressing the left or right arrow keys until the whole classname is selected. Making predictable the selection of classnames may seem petty or unnecessary, but it eliminates another repetitive task which would otherwise be a burden on my concentration.

When taken as a whole, these small time-saving techniques allow designer-frontenders to work more quickly while avoiding the dull tasks for which we invented computers in the first place. Much of the thinking here is similar to peoples' reasons for using Vim, Emacs or Renoise.

### Predictability means more room for creativity
I work between many projects, often jumping into legacy codebases to add features or fix bugs. Being able to rely on the fact that every list in every project will be namespaced like this...
```html
<ul class="element__list">
    <li class="element__item">
        <a
        class="element__anchor"
        href="#">Hiya world</a>
    </li><!-- .element__item -->
</ul><!-- .element__list -->
```
...means that I don't need to re-aquaint myself with each project's naming convention every time. It also means that I don't need to waste time reinventing the wheel whenever I give classnames to an element, and makes generic styles easier to share between projects.

As mentioned, there can be a high cognitive burden to designing in code, and by making as much of our projects as predictable, modular, and reusable as possible, we can help reduce this burden.

I highly recommend using [Emmet](https://docs.emmet.io) to write your markup and Stylus. In addition to the speed and focus benefits outlined above, there's a serious consideration in reducing the risk of repetitive strain injury over time. Using Emmet does necessitate learning a (quite intuitive) syntax, but there is an [excellent cheat sheet](https://docs.emmet.io/cheat-sheet) to refer to, and I consider the benefits well worth this small cost.

To be clear, all of these decisions have been made to promote designer/engineer happiness, and should not be used as justification for running a team over it's capacity. If you're regularly having to work overtime to meet your employer's deadlines, your employer likely doesn't deserve you.

### Readability and engineer quality of life
We value very highly readability and engineer quality of life. There's a fair amount to cover here, but most of it can be summarised as follows: engineer-facing code should be abstracted enough to be simple for humans to read and write, and we'll then use the computer to do what computers do well, and minify, compile, transpile etc. our code to as small a file-size as possible.

Keeping this separation of concerns in mind, one of the reasons that we've chosen Stylus over SCSS is that it has a cleaner, more readable syntax, which removes the burden of closing CSS blocks. Handling this with indentation is preferable to manually moving closing curly braces around, checking the file compiles, and then scouring your file to try to find the errant curly brace.

Some argue that staying as close as possible to the CSS syntax is safer, but I would guess that to believe this is true, these people must write very few lines of CSS themselves on a daily basis. For decades, programming languages have introduced abstractions to reduce the ability of engineers to introduce bugs into their codebase, and to give engineers the tools to work more quickly and at a higher level of thought. Rust's [Result type](https://doc.rust-lang.org/std/result/enum.Result.html), or Go's [Garbage Collector](https://blog.golang.org/ismmkeynote) are great examples of why this is a solid, time-tested idea.

To this end, our build pipeline uses PostCSS with Autoprefixer, esbuild, Terser and clean-css, so that humans never have to think about vendor prefixes, bundling or minification. This separation allows us to use verbose, human-readable colour names, for example, so we can use `color white` and have it compile as `color: #fff;`.

These values extend throughout our work, being pretty much an extension of the [Zen of Python](https://www.python.org/dev/peps/pep-0020), from the Python programming language. Here are some of the Zen of Python's 19 aphorisms:

> Beautiful is better than ugly.

> Explicit is better than implicit.

> Simple is better than complex.

> Flat is better than nested.

> Sparse is better than dense.

> Readability counts.

> Special cases aren't special enough to break the rules.

### Ordering of CSS properties
This is one of the conventions over which engineers could argue in perpetuity. I've chosen not to go with alphabetical ordering of properties here, as that is rarely how humans think of their styles when designing. Instead we first write the very high-level conceptual properties, like transition and z-index, and then we move from the outside of the box-model inwards. We also stick to the common directional ordering in the css spec: top, right, bottom, left. Here's a (slightly nonsensical) example of a CSS block to illustrate this:

```stylus
.element_class_name
    transition()
    z-index 30
    will-change right
    position absolute
    top 0
    right 0
    mt()
    margin-right sp(2)
    box-shadow inset 0 -2px 0 $cl--med
    border 1px solid $cl--first--low
    background-color $cl--first
    padding sp(1/2) sp(1)
    display-as-heading($heading-level: 4)
    text-shadow 0 0 .1em $cl--first--low
    color white
```

### Markup style
We always comment closing tags of elements which have one or more child elements. This may seem laborious at first, but once you've set up your text-editor to do this automatically on expanding Emmet's HTML shorthand, it will likely start to seem irresponsible to go back to uncommented closing tags. Your codebase _will_ change over time, as client/product requirements change in an Agile workflow, and it really helps the readability of your code to be able to discern an element's class without travelling up the file trying to find the opening tag of an anonymous `</div>`.

For elements with more than one attribute, we keep one attribute to a line. The first example here is easier for a person to scan than the second:
```html
<a
class="global_header__hello_world__anchor"
id="global_header__hello_world__anchor"
aria-label="A photograph of planet Earth from space"
title="Link to a Wikipedia article about the Hello World program"
href="https://en.wikipedia.org/wiki/%22Hello,_World!%22_program">
    <img
    class="global_header__hello_world__anchor__image"
    src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/97/The_Earth_seen_from_Apollo_17.jpg/1280px-The_Earth_seen_from_Apollo_17.jpg">
</a><!-- .global_header__hello_world__anchor -->
```
```html
<a class="global_header__hello_world__anchor" id="global_header__hello_world__anchor" aria-label="A photograph of planet Earth from space" title="Link to a Wikipedia article about the Hello World program" href="https://en.wikipedia.org/wiki/%22Hello,_World!%22_program"><img class="global_header__hello_world__anchor__image" src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/97/The_Earth_seen_from_Apollo_17.jpg/1280px-The_Earth_seen_from_Apollo_17.jpg"></a>
```
Always have an element's classname as the first attribute in the opening tag, so that you and other engineers will know for certain where to quickly find it.

Where possible, avoid using capitals in file names or in comments, so that other engineers who search their projects with case-sensitivity turned on will know not to use capitals, removing the need for them to search the codebase twice for each term.

### Naming mixins and variables
Where appropriate, name mixins and variables after their corresponding Emmet abbreviation. for example, `pos-r()` corresponds to Emmet's abbreviation for `position relative`, and `$bdrs`, our variable for setting a global `border-radius`, corresponds to Emmet's abbreviation for `border-radius`.

### Modified BEM and non-presentational classnames
Firstly, we should always strive to keep content separate from presentation. This extends to classnames; name the element by what it _is_ or what it _does_, not by how it displays. This is often more difficult than it might at first seem, but resist the urge to name elements something like `child_pages__grid__card--column_two` or `large_red_popup`. The thinking behind this is that after a round of client/product-owner feedback, `large_red_popup` will become `small_turquoise_accorion`, and you'll wish you had named it `office_contact_details`. We're also, thankfully, far along enough in the evolution of the tools available to frontend engineers that we can make any (sensibly) conceivable layout without relying on modifier classnames, as do frameworks like Bootstrap or Foundation.

Our main modification to the BEM naming system is that we use underscores in place of BEM's single hyphen. Note that we still use double hyphens for the less common modifier classes. The thinking here is that it empowers engineers to either select the whole classname, or to jump their selection between words in a classname by holding different modifier keys as they select, which isn't possible using hyphens in most text editors out of the box.

Another slight modification, again in the spirit of strong readability, is going as long as you like with your classnames. The length of classnames bears a practically meaningless impact on performance; it is of such minor magnitude that the energy one uses thinking about it is utterly wasted.

We usually keep the parent element in the classname where sensible, to keep control over the scoping of our styles, providing we're not intending to build a component with global scope. For example, `global_header__contact_details__anchor` has a more predictable scope than `contact_details__anchor`. It is permissible to repeat ourselves a little for the benefit of fewer merge conflicts or unexpected bleeding over of styles on large projects. For the same reason, mixins are generally preferable to extends or utility classes.

Do your utmost to avoid using numbers in classnames. Numbers only break a classname if used at the beginning of the classname, but codebases can change dramatically through time and this can be a frustrating issue to debug, particularly for juniors who may not know about this quirk of CSS. It may seem overly cautious, but it's preferable to wasting half of a day of your life because somebody took styles of an element into the global scope by changing `article_index__1st_priority_article` to `1st_priority_article` rather than `first_priority_article`.

> There are only two hard things in Computer Science: cache invalidation and naming things.

_Phil Karlton_

### Includes and SVG
Using inline SVG files is a great idea, saving requests in the request/response cycle, and making it easier for us to extend our BEM classnames to SVG elements and paths. We use file includes for inline SVG files, to keep our templates clean.

### Why have you chosen Stylus over SCSS?
This is contentious, so I will address it in greater depth in a future blog post. I know that responsible engineers will often side with a tool that has been chosen by the community at large over a better, less supported tool. It is true that SCSS has won the preprocessor wars, but Stylus gives us objectively greater flexibility in many situations, has libraries which are objectively better than their SCSS counterparts, ([Rupture](https://github.com/jescalan/rupture) for instance) and is quicker and less frustrating to write, read and debug. Stylus is actively supported and very well-documented, and will have little need of updates until the CSS spec changes fairly dramatically.

In use, SCSS offers thousands more opportunities per year to make simple errors and break engineer flow, even using Emmet. In addition, Stylus' unique features like property lookup and partial reference have proven very helpful when using BEM.

### A summary of the methodology decisions made in Tenet
It is said that no plan survives first contact with the enemy, and in the heat of looming deadlines, Friday afternoons, and `todo: refactor this later` it can be very tempting to make exceptions to sensible rules. This is where technical debt creeps in, waiting for a future, hugely inconvenient time to bite you, your teammates, or engineers you will never meet.

> The true meaning of life is to plant trees, under whose shade you do not expect to sit.

_Nelson Henderson_