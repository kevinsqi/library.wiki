## ForwardJS conference day (July 28)

### React application architecture panel
 
* CSS is a pain point. Solutions?
  * "CSS is like you're riding a bike, but the bike is on fire.. everything is on fire." - Ben Alpert
  * Some people use inline styles, netflix guy uses LESS
  * twitterguy: migrating from CSS to inline styles was difficult because it was hard to trace down what a rule did and which elements it applied to. Seems like a good reason to use inline styles at scale.
* Ben Alpert - better to not have abstraction than have wrong abstraction. DRY can be dangerous. WET: "write everything twice".
* Async?
  * promises + axios (common)
  * twitterguy: redux-thunk
  * Ben Alpert: problem with promises - they can't be canceled (e.g. when you switch pages). Sounds like they use relay, which has a promise interface but may not use promises under the hood?
* UI component state (e.g. dropdowns) - can keep locally in component
  * "People are a little too scared to use state" - Ben Alpert
  * JSX was a result of having it be familiar to FB devs which had a similar tool

### The web meets the Virtual and Holographic worlds (Max Firtman)

* Hololens is ultra cool. Aware of 3D space.
* APIs
  * WebBluetooth
  * Voice transcription API - cool, experimental
  * Adding an iframe param to make cardboard work for 3D content?

### React Native: Learn from our mistakes (Joe Fender)

* TODO try out firebase https://firebase.googleblog.com/2016/01/the-beginners-guide-to-react-native-and_84.html
* TODO check out react native "contrib" components (e.g. Icon?)
* TODO look into NavigatorExperimental? https://medium.com/@dabit3/first-look-react-native-navigator-experimental-9a7cf39a615b#.g2cv454th
* Landscape mode with onLayout listener + state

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

* graphqlhub.com
  * use ctrl + space to open autocomplete options
  * cmd + enter to run query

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

Query multiple tables in one fetch, joins, n+1 REST fetching.

```
{
  github {
    user(username:"iqnivek") {
      id
      repos {
        name
        commits(limit: 3) {
          message
        }
      }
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

Looking at an example of graphql implemented on top of REST API: https://github.com/graphql/swapi-graphql

* Clone repo, run npm install and npm start
* Look at server logs when executing e.g.:

```
{
  person(personID:4) {
    name
    birthYear
    height
    homeworld {
      name
      diameter
      residentConnection {
        edges {
          node {
            name
          }
        }
      }
    }
  }
}
```

Top level operations:

* `query <queryname>`
* `mutation` (i.e. create/update/delete)
* `subscription` (open socket for realtime applications)
* `fragment` (reusable/composable partial queries)

Passing arguments to query:

```
query TestGithub($username: String!) {
  github {
    user(username: $username) {
      id
      repos {
        name
        commits(limit: 3) {
          message
        }
      }
    }
  }
}

# In query variables window
{
  "username": "dhh"
}
```

Use fragments to remove duplication. Original:

```
query TestGithub($username: String!) {
  github {
    user(username: $username) {
      id
      repos {
        name
        commits(limit: 3) {
          message
        }
      }
    }
    repo(name: "graphql", ownerUsername: "facebook") {
      name
      commits(limit: 3) {
        message
      }
    }
  }
}
```

After:

```
query TestGithub($username: String!) {
  github {
    user(username: $username) {
      id
      repos {
        ...RepoInfo
      }
    }
    repo(name: "graphql", ownerUsername: "facebook") {
      ...RepoInfo
    }
  }
}

fragment RepoInfo on GithubRepo {
  name
  commits {
    message
  }
}
```

Aliases (which are much nicer than processing data structure)

```
{
  company_name: company
}
```

Conditionals ("directives"). If showAvatar starts as false, graphQL's query diffing makes it so if you flip it to true, it'll diff the difference between the two queries and only fetch avatars.

```
query TestGithub($showAvatar: Boolean!) {
  // ...
  {
    avatar_url @include(if: $showAvatar)
  }  
}
```

Learning graphql repo: https://github.com/samerbuna/learning-graphql (need to run with node 6)

Learning resource: https://learngraphql.com/

Reading queries from commandline: https://github.com/reactjscamp/learn-graphql/commit/55f52cb8ef19b469b74a17dd288cb07dde9b5dd7

Use nodemon to not have to restart node server

Only difference with mutations: mutations are executed serially, queries are executed in parallel.


Look into: 
* Postgres.app
* Postico (GUI for postgres)

Inline fragments

```
{
  person(id: 2) {
    id
    lastName
    email
    ... on Employee {
      id: employeeID
    }
    ... on Person {
      id: personID
    }
  }
}
```

Demonstrate n+1 query problem with postgres logs.

How to solve the n+1 problem: "batching" (dataloader): Execute first query but DEFER nested queries until you have all of the child ids.

Node querying by global ID

```
{
  node(id: "UGVyc29uOjE=") {
    ... on Person {
      fullName
    }
  }
}
```

Using connections for pagination

```
{
  personConnection(first:2, after:"YXJyYXljb25uZWN0aW9uOjI=") {
    edges {
      node {
        fullName
      }
      cursor
    }
  }
}
```

Example Relay app: rjrjs.com

Homework
* Fix ordering
* Fix what happens when invalid ids are fetched