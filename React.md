## React Internals

* https://medium.com/dailyjs/the-how-and-why-on-reacts-usage-of-linked-list-in-fiber-67f1014d0eb7
* Detailed review of React source https://github.com/SaeedMalikx/React-Fiber-Architecture
* DIY guide to building your own React https://github.com/pomber/didact
* How JSX works https://jasonformat.com/wtf-is-jsx/
* React Fiber Architecture
  * https://www.reddit.com/r/reactjs/comments/976isr/react_fibers_source_code_contains_precise/
  * https://github.com/acdlite/react-fiber-architecture


## Misc

* Absolute imports with create-react-app https://medium.com/@ktruong008/absolute-imports-with-create-react-app-4338fbca7e3d
* Typescript with create-react-app https://levelup.gitconnected.com/typescript-and-react-using-create-react-app-a-step-by-step-guide-to-setting-up-your-first-app-6deda70843a4
* General common patterns (HOCs, renderprops, and context provider): http://lucasmreis.github.io/blog/simple-react-patterns/
* Useful article on higher order components: https://reactjs.org/docs/higher-order-components.html
* [Functions as child components](https://medium.com/merrickchristensen/function-as-child-components-5f3920a9ace9#.1aoj13h3x) pattern
* Offline-first frontend approach - [use a command queue](https://news.ycombinator.com/item?id=13245647)
* You can use `{' '}` to insert intentional whitespace
* `<select value={this.props.value}>` will not DESELECT if this.props.value changes to `null` when the default option is `''`
* Controlled form components: https://facebook.github.io/react/docs/forms.html
* Passing additional data args in event binding: https://facebook.github.io/react/tips/communicate-between-components.html
* AirBnB style guide: https://github.com/airbnb/javascript/tree/master/react
* React.addons.classSet https://facebook.github.io/react/docs/class-name-manipulation.html

Nice npm modules for referencing configuration, testing, etc:

* https://github.com/borisyankov/react-sparklines
* https://github.com/reactjs/react-redux

Testing

* Accessing props and methods with Enzyme
  * Props: `shallow(<MyComponent />).props().foo`
  * Custom methods: `shallow(<MyComponent />).instance().myCustomMethod()`

### Style guide

Based on Airbnb's style guide:

* Prefix pure getter functions with `get`
* Prefix functions that return JSX with `render`
* Prefix event handlers with `on`. Also, can add specificity to suffix, e.g. `onChangeDate`
* If the function is not any of the above, it can probably be put in a module and imported

### Mounting components from ajax requests with rails and react-rails

https://github.com/reactjs/react-rails/issues/245

If you have an unobtrusive binding with `data-initialize=render_react_component` on the component's node (which you can pass to `react_component` as an html option), you can get the node mounted when it's injected into the DOM by calling `React.render` similar to how [ReactRailsUJS.mountComponents implements it.](https://github.com/reactjs/react-rails/blob/1c03b00b8105c78fbf674abe34be4941084bede4/lib/assets/javascripts/react_ujs.js.erb#L31-L46)
