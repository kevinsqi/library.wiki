
Don't forget to set up screensharing/screenhero for Nat

Explain what GraphQL is (query language AND runtime):

There are two parts of GraphQL: the query language (client) and server. First, the query language:

## The query language

Explore GraphQLHub:

* Syntax
  * arguments
  * aliases
* introspective autocomplete
* [github](https://www.graphqlhub.com/playground?query=%7B%0A%20%20github%20%7B%0A%20%20%20%20repo(name%3A%20%22react%22%2C%20ownerUsername%3A%20%22facebook%22)%20%7B%0A%20%20%20%20%20%20commits(limit%3A%205)%20%7B%0A%20%20%20%20%20%20%20%20message%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20issues(limit%3A%205)%20%7B%0A%20%20%20%20%20%20%20%20user%20%7B%0A%20%20%20%20%20%20%20%20%20%20login%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%20%20comments%20%7B%0A%20%20%20%20%20%20%20%20%20%20body%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%20%20user(username%3A%20%22iqnivek%22)%20%7B%0A%20%20%20%20%20%20repos%20%7B%0A%20%20%20%20%20%20%09name%0A%20%20%20%20%20%20%20%20commits(limit%3A%201)%20%7B%0A%20%20%20%20%20%20%20%20%20%20message%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D)
* Can also specify "mutations", which modify data, but won't delve into that

## The server

GraphQL's server can be backed by anything - a SQL database, a REST API (that's what GraphQLHub does), etc.

Let's build something that could be a server for a very common type of client - one with posts, comments, and each comment has username & avatar... sort of like facebook.

<img src="http://i.imgur.com/ig56gv3.jpg" style="width: 200px" />

https://github.com/iqnivek/graphql-postgres-express-demo

Remove and re-implement "set up schema" section - the juicy stuff.

First, let's just grab an array of posts with titles.

```
const postType = new GraphQLObjectType({
  name: 'Post',
  fields: {
    title: {
      type: GraphQLString
    }
  }
});

const schema = new GraphQLSchema({
  query: new GraphQLObjectType({
    name: 'RootQuery',
    fields: {
      posts: {
        type: new GraphQLList(postType),
        resolve: () => {
          return pgpool.query(`
            SELECT * FROM posts
          `, []).then((result) => result.rows);
        }
      }
    }
  })
});
```

Now lets get the comments for each post:

```
const commentType = new GraphQLObjectType({
  name: 'Comment',
  fields: {
    text: {
      type: GraphQLString
    }
  }
});

const postType = new GraphQLObjectType({
  name: 'Post',
  fields: {
    title: {
      type: GraphQLString
    },
    comments: {
      type: new GraphQLList(commentType),
      resolve: (obj) => {
        return pgpool.query(`
          SELECT * FROM comments
          WHERE post_id = $1
        `, [obj.id]).then((result) => result.rows);
      }
    },
  },
});
```

Now lets pass a limit to the number of comments for each post as an argument:

```
const postType = new GraphQLObjectType({
  name: 'Post',
  fields: {
    title: {
      type: GraphQLString
    },
    comments: {
      type: new GraphQLList(commentType),
      args: {
        limit: {
          type: GraphQLInt,
        }
      },
      resolve: (obj, args) => {
        return pgpool.query(`
          SELECT * FROM comments
          WHERE post_id = $1
          LIMIT $2
        `, [obj.id, args.limit]).then((result) => result.rows);
      }
    },
  },
});
```

You'll end up with [this query](http://localhost:3000/graphql?query=%7B%0A%20%20post(id%3A1)%20%7B%0A%20%20%20%20id%0A%20%20%20%20title%0A%20%20%7D%0A%20%20posts%20%7B%0A%20%20%20%20id%0A%20%20%20%20title%0A%20%20%20%20comments%20%7B%0A%20%20%20%20%20%20id%0A%20%20%20%20%20%20text%0A%20%20%20%20%20%20user%20%7B%0A%20%20%20%20%20%20%20%20username%0A%20%20%20%20%20%20%7D%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D).

Q: what's the issue with this implementation if we're fetching lots and lots of posts?

A: N+1 queries

Q: okay, so there's this thing called DataLoader. How do you think it works - how would you fix the N+1 problem on the first hit (i.e. no caching)? What's the minimum number of queries you need to execute?

A: batch up all the post ids first! 2 queries.

How clients use it - clients would be able to query the server (just look at the query string from /graphql?query=) using the queries shown on the left.

## Benefits

Q: What benefits might you get?

A:

* Declarative - good because you have guaranteed typechecked schema of what the data looks like. If the schema changes, the client will get an error right along with their query (demonstrate with GraphQLHub)
* vs REST
  * Saves on network roundtrips when fetching complex object graphs
  * REST usually fetches more than you need
* vs custom, ad-hoc API endpoints
  * Usually these need to define a custom endpoint per view - causes maintenance and larger codebase
* Strongly typed - demonstrate validations

Not everything is perfect, of course. Writing the server can be hard, and performance with arbitrary queries is still a question even with DataLoader.

Explain how react + relay fit into the picture (talk about subcomponents and show FB sketch).

In summary, graphql is hella cool, not ready for prime time yet, but may become something in the future.