
Don't forget to set up screensharing/screenhero for Nat

Explain what GraphQL is (query language AND runtime):

There are two parts of GraphQL: the query language (client) and server. First, the query language:

## The query language

Explore GraphQLHub:

* Syntax
  * arguments
  * aliases
* introspective autocomplete
* [giphy](https://www.graphqlhub.com/playground?query=%23%20Hit%20the%20Play%20button%20above!%0A%23%20Hit%20%22Docs%22%20on%20the%20right%20to%20explore%20the%20API%0A%0A%7B%0A%20%20graphQLHub%0A%20%20giphy%20%7B%0A%09%09random(tag%3A%22javascript%22)%20%7B%0A%20%20%20%20%09id%0A%20%20%20%20%20%20url%0A%20%20%20%20%20%20images%20%7B%0A%20%20%20%20%20%20%20%20original%20%7B%0A%20%20%20%20%20%20%20%20%20%20url%0A%20%20%20%20%20%20%20%20%7D%0A%20%20%20%20%20%20%7D%0A%20%20%09%7D%0A%20%20%20%20search(query%3A%22dat%20boi%22)%7B%0A%20%20%20%20%20%20url%0A%20%20%20%20%7D%0A%20%20%7D%0A%7D)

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