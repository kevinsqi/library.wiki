[Interview reference](https://github.com/iqnivek/interviews/wiki/Javascript)

* [[JSConf Hawaii 2019]] conference notes
* Async/await reference https://javascript.info/async-await
* Use `npx` instead of `npm install -g` (e.g. for create-react-app)
* Converting old modules to being importable using imports-loader and exports-loader: https://medium.com/webpack/how-to-cope-with-broken-modules-in-webpack-4c0427fb23a
* Mocha - Use `describe.only('...')` and `it.only('...')` to run individual tests in a suite
* Perf in Chrome devtools: go to "..." menu, "More tools => Rendering", and enable "Paint flashing" and "Scrolling performance issues"
* Can wrap switch case statements in brackets (`case 'foo': { ... }`) to have block scoped variables in ES6
* Promises can be chained on even after the original async request is completed, and they'll execute immediately. Useful for implementing e.g. queued analytics tracking.
* Since calling preventDefault() on a touchstart or the first touchmove event of a series prevents the corresponding mouse events from firing, it's common to call preventDefault() on touchmove rather than touchstart
* Use `_.debounce` to limit calls within a timeframe
* Filter objects with underscore with `_.pick(obj, function(value, key) { return key !== 'unwantedKey' })`
* Date manipulation
  * Shift date by number of days: `date.setDate(date.getDate() + numDays)`
* `Number.MAX_VALUE` and `Number.MIN_VALUE` for min/max possible
* Use [polyglot.js](https://github.com/airbnb/polyglot.js) for javascript I18n?
* Preserve correct datatypes when doing jQuery ajax POST by setting these options: `{ contentType: 'application/json', data: JSON.stringify(...) }`