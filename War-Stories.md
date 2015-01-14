## IE8 type checking inconsistency

DOM Text nodes can't be identified with toString.

On Chrome:

```
Object.prototype.toString.call(document.createTextNode('foo'))
=> "[object Text]"
```

On IE8:

```
Object.prototype.toString.call(document.createTextNode('foo'))
=> "[object Object]"
```


Instead, you can use this check, which is consistent in both browsers:

```
document.createTextNode('foo').nodeName
=> "#text"
```