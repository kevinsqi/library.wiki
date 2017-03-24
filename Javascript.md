## Reference

[Interview reference](https://github.com/iqnivek/interviews/wiki/Javascript)

## Performance

* Chrome devtools: go to "..." menu, "More tools => Rendering", and enable "Paint flashing" and "Scrolling performance issues"

## Other

* Use `_.debounce` to limit calls within a timeframe
* Filter objects with underscore with `_.pick(obj, function(value, key) { return key !== 'unwantedKey' })`
* Date manipulation
  * Shift date by number of days: `date.setDate(date.getDate() + numDays)`
* `Number.MAX_VALUE` and `Number.MIN_VALUE` for min/max possible
* Use [polyglot.js](https://github.com/airbnb/polyglot.js) for javascript I18n?
* Preserve correct datatypes when doing jQuery ajax POST by setting these options: `{ contentType: 'application/json', data: JSON.stringify(...) }`