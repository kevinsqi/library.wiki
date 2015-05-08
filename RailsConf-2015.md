https://docs.google.com/presentation/d/1YkmfQrhoZfx0YAae84VFTNefkWTAtx0Zyveuri_Qmhk/edit#slide=id.p

* isomorphic javascript (js prerendered serverside)
* react-assets
* rails-assets
* Can split out different sets of tests in CI + Github
* `vim :%s/aaaa/bbbb/gc` interactive prompting for whether to replace
* HTTP request status codes
* git bisect, git rebase -i


### ES6

* https://github.com/lukehoban/es6features
* `let`, e.g. `for (let i = 0, ...)`
* class declarations, `get`
* arrow lambdas with `this` binding

### Visual CSS diff

* imagemagick: `compare -metric PAE -subimage-search -dissimilarity-threshold 1`

### SVG

* https://github.com/mbostock/d3/wiki/Tutorials
* http://www.cheat-sheets.org/own/svg/index.xhtml


### Microservices

* Never share databases
* Microservices - schema-based over schemaless (protocol buffers over json)?

### Scaling Rails for Black Friday and Cyber Monday

* Page caching, 60% cache hit rate
* IdentityCache for query caching - a huge percentage of cache hits
* statsd + statsd-instrument for perf dashboard
* Simulating high load with genghis khan
* shopify/toxiproxy to simulate slow/down 3rd party services (can write tests with toxiproxy)
