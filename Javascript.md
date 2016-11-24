Nice npm modules for referencing configuration, testing, etc:

* https://github.com/borisyankov/react-sparklines
* https://github.com/reactjs/react-redux

## React

* You can use `{' '}` to insert intentional whitespace
* `<select value={this.props.value}>` will not DESELECT if this.props.value changes to `null` when the default option is `''`
* Controlled form components: https://facebook.github.io/react/docs/forms.html
* Passing additional data args in event binding: https://facebook.github.io/react/tips/communicate-between-components.html
* AirBnB style guide: https://github.com/airbnb/javascript/tree/master/react
* React.addons.classSet https://facebook.github.io/react/docs/class-name-manipulation.html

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


----

## Plain Javascript

* How the event loop works [talk](https://www.youtube.com/watch?v=8aGhZQkoFbQ)
  * Javascript runtime is single-threaded, but browser/node runtime has other tools.
  * For browsers, setTimeout is a webapi. Waits and then puts your callback in the task queue.
  * Event loop waits until JS stack is clear, and then takes first item in task queue.
  * This explains setTimeout(..., 0): it waits until stack is clear
* Use [polyglot.js](https://github.com/airbnb/polyglot.js) for javascript I18n?
* Preserve correct datatypes when doing jQuery ajax POST by setting these options: `{ contentType: 'application/json', data: JSON.stringify(...) }`