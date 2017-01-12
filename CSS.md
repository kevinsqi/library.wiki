## BEM

## OOCSS

## SMACSS

## Tips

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