## Tips

* Nice-looking diagonal linear gradients, e.g. `background: linear-gradient(to right top, #944492 0%, #d96275 100%)`
* CSS protips: https://github.com/AllThingsSmitty/css-protips
  * adding border skipping last child: `ul li:not(:last-child) { border: ... }`
* Use rem instead of em for spacing (it's independent of current element font size)
* CSS animations (for e.g. bar charts) http://stackoverflow.com/a/22719168/341512

### Overflowing with ellipsis

```
text-overflow: ellipsis;
overflow: hidden;
white-space: nowrap;
```

## CSS architecture

Articles

* List of parts of a styleguide https://medium.com/eightshapes-llc/picking-parts-products-people-a06721e81742#.x440297wl
* CSS namespaces (good) http://csswizardry.com/2015/03/more-transparent-ui-code-with-namespaces/
* Spacing https://medium.com/eightshapes-llc/space-in-design-systems-188bcbae0d62#.50t8f3y9m
  * Scale spacing options nonlinearly

Tips

* Use separate files for each component
* Avoid deep nesting - create new namespaced classes instead
* Use content-independent classnames when possible - avoid creating classnames that are coupled to the content of the component (e.g. "doctor-card") unless needed, since it prevents reusability [(source)](http://nicolasgallagher.com/about-html-semantics-front-end-architecture/)
* Use a prefix of `js-` in front of classes which are purely JS hooks and have no associated styling [(source)](http://nicolasgallagher.com/about-html-semantics-front-end-architecture/)
* Put media query rules alongside the components they apply to (colocation), instead of having a big block of media query rules that applies to multiple components. This means you'll redeclare the media query multiple times, but that's okay. [(source)](https://smacss.com/book/state)
* To size block-level content, make content 100% width and use grid wrapper to constrain size

### BEM

![](http://i.imgur.com/ierpgog.png)

* Block - a component
* Element - parts of a block, semantically tied to block
* Modifier - modifies blocks or elements

Frameworks that use BEM:

* [Material design lite](https://getmdl.io/components/index.html#cards-section)
* [Salesforce Lightning](https://www.lightningdesignsystem.com/components/button-groups/)

### SMACSS

Categories

* Base - overrides of element selectors, e.g. h1, body, etc
* Layout - divide page into sections (1+ modules), use `layout-` prefix
* Modules - reusable parts
* State - states of modules/layouts, can use `is-<adjective>` format, e.g. `is-hidden`
* Theme - (optional) describes modules/layouts

Thoughts: layout vs module seems like a somewhat arbitrary distinction.

Ideas

* **Co-locate media query rules with the specific module it applies to, instead of having a big block of media query rules**
* Shouldn't include nested parent-child dependencies with state (e.g. active) - [example](https://smacss.com/book/state). Just add state directly to child, to keep modules independent.
* Avoid conditional styling based on location, e.g. `.pod { ... }; #sidebar .pod { ... }`. Instead, do something like `.pod { ... }; .pod-callout { ...}; .pod-constrained { ... }` where both instances inherit from `.pod`. [more detail](https://smacss.com/book/type-module)
* Only states should have `!important`, and you shouldn't use it unless needed, but it can be necessary
* If a state is module-specific, it should include module name, e.g. `is-tab-active`

### A case for non-semantic, reusable CSS

* moves complexity/semantics to html, but it's composable and reusable
  * can use react components to deduplicate html structures
* it's the approach that bootstrap takes, and basscss, and many others - it definitely works for larger systems in a general way
* word-processor/squarespace point of view - each section of text-align-center is manually done
* using @extend is fine, but you still have to create new names for everything - a lot of the time you won't need those abstractions. you may have wrapper divs sometimes. but much fewer named divs
  * think of nonsemantic divs as anonymous (unnamed) functions

## Styleguide

[Solid by Buzzfeed](http://solid.buzzfeed.com/) - really good styleguide example. Uses responsive utility classes extensively, well thought out categories and organization.

[US Web Design Standards](https://standards.usa.gov/) - great accessibility considerations for all different kinds of elements (aria, scope/role)

[HTML semantics](http://nicolasgallagher.com/about-html-semantics-front-end-architecture/) - just agree

[Taking Pattern Libraries to the next level](https://www.smashingmagazine.com/taking-pattern-libraries-next-level/)

* Tips to keep it non-dead
  * Have a "federated design team", or representatives from across teams - design, eng, etc. - instead of just one person in charge
  * Instead of being too restrictive on what patterns the library accepts, be more permissive - **if a proposed pattern has a purpose not shared by any other pattern and if a real-life use case for it exists**
* Need to show components being used in context to have a good idea of how to use (example is GE's predix system). Can also have link-outs from pattern library to representative use case pages.
* Config for each component, defining photoshop/sketch files, etc. "For every single component, we’d additionally define a plain text “config” file with its “properties”, maybe conveniently stored as a JSON/Markdown file — this file would document all the properties and relationships of that component. Among these properties could be the tags associated with it, isolated view for the component (for QA), a link to the Dropbox-file containing the Photoshop/Sketch version of the module and people responsible for that family of components, as well as other relationships."

[Material design](https://material.io/guidelines/#introduction-principles)

* each layer has thickness, in 3D space, casting shadows naturally
* [nice color palette](https://material.io/guidelines/style/color.html#color-color-palette)

Airbnb

* Uses Airshots to [preview app in any device and language](http://i.imgur.com/5HVXGqn.png)

[Atomic Design](http://atomicdesign.bradfrost.com/table-of-contents/)

* Deprecating styles: https://github.com/salesforce-ux/sass-deprecate
* Communicate change with changelogs

Bootstrap 4

* Typography - .h1 through .h6 classes are also available, for when you want to match the font styling of a heading but cannot use the associated HTML element
* Utilities - [spacing](https://v4-alpha.getbootstrap.com/utilities/spacing/), [border radius](https://v4-alpha.getbootstrap.com/utilities/borders/#border-radius)
* [Display headings](https://v4-alpha.getbootstrap.com/content/typography/#display-headings)

