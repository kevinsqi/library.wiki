## Async redux (Freddy Rangel, July 27)

* Slides: https://speakerdeck.com/freddyrangel
* Github repo: https://github.com/freddyrangel/async-in-redux-workshop

Notes

* middleware because redux is pure/functional and async is inherently side-effecty
* nonblocking fibonacci generator http://codepen.io/kevinqi/pen/wWXjxN


todo

* https://facebook.github.io/react/blog/2016/07/22/create-apps-with-no-configuration.html
* try to remember presentation/workshop format, really good
* look into freddy's react d3 workshop (github repo?)
* get workshop video?
* js promises
* vim nerdtree
* resolving top-level src classes without ../../.. etc (see webpack config)
* stage 2 es7 syntax `handleIncrement = () => this.setState(...)`
  * babel-plugin-transform-class-properties
* parallel webpack
* generators book?? (write your own transpiler) http://es2015generators.com/
* redux promise middleware

## Relay and GraphQL (Samer Buna)

* graphqlhub.com (use ctrl + space to open autocomplete options)
Introspective schema

```
{
  __schema {
    queryType {
      fields {
        name
        description
      }
    }
    types {
      name
    }
  }
}
```

Query multiple tables in one fetch

```
{
  github {
    user(username:"iqnivek") {
      id
    }
    repo(name:"graphql", ownerUsername:"facebook") {
      name
      commits {
        message
      }
    }
  }
}
```
