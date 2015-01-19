* Enable copy-pasting: https://www.liberiangeek.net/2013/09/copy-paste-virtualbox-host-guest-machines/
* Accessing localhost server at http://10.0.2.2:3000 http://stackoverflow.com/questions/1261975/addressing-localhost-from-a-virtualbox-virtual-machine
* Set higher resolution (desktop right click -> properties)
* Configuring VM to reduce crashing: increase memory size, enable hardware virtualization?

### Using the debugger

* Use the IE8 debugger (F12)
* Set breakpoints and look at "Locals" tab - then do the same in Chrome debugger and compare state
* Use interactive console to run snippets
  * If console returns `{...}`, add a watch on the variable instead to inspect inside

## War Stories

#### IE8 type checking inconsistency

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