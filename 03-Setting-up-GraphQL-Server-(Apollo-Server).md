GraphQL is a technical specification, which can be found here:

https://facebook.github.io/graphql/

There are numerous implementations of this spec, and the implementation we will be using is called **Apollo Server**:

- GitHub - https://github.com/apollographql/apollo-server
- Documentation - https://www.apollographql.com/docs/apollo-server/

It is worth reading the documentation page referenced above at some stage, it provides a good overview of all the Apollo tools. 
We will be using some of them later in the workshop. 

We need to install the following packages:

```
yarn add apollo-server graphql
```

Once those packages are installed, let's create a new folder called server in the root of the project and add an empty file within it called index.js.

Add the following to ./server/index.js:
``` js
const { ApolloServer, gql } = require('apollo-server');

// The ApolloServer constructor requires two parameters: your schema
// definition and your set of resolvers.
const server = new ApolloServer({ typeDefs, resolvers });

// The `listen` method launches a web server.
server.listen().then(({ url }) => {
  console.log(`🚀  Server ready at ${url}`);
});
```

A grapqhl server requires two things: schema and resolvers.

1) Schema defines the structure of data that clients can query. 

Let's create a minimal simple schema to manually test the GraphQL setup. 
In ./server/index.js add this to the file just before creating the server:
```js
const typeDefs = gql`
  # Comments in GraphQL strings (such as this one) start with the hash (#) symbol.

  # This "Status" type defines the queryable fields of the status of an api.
  type Status {
    code: Int
    message: String
  }

  # The "Query" type is special: it lists all of the available queries that
  # clients can execute, along with the return type for each. In this
  # case, the "status" query returns Status (defined above).
  type Query {
    status: Status    
  }
`;
```

We've defined our schema, but Apollo Server doesn't know what to do when a certain query is executed. To fix this, we create a resolver.

Resolvers tell Apollo Server how to fetch the data associated with a particular type. Let's add the following just after the schema definition in our index.js:
```
const resolvers = {
  Query: {
    status: () => ({
      code: 200,
      message: "GraphQL status: OK"
    })
  }
};
```

Here we have harcoded the status of the api. We return an object that matches the schema definition.

This is how the whole file looks like now:

``` js
const { ApolloServer, gql } = require('apollo-server');

const resolvers = {
  Query: {
    status: () => ({
      code: 200,
      message: "GraphQL status: OK"
    })
  }
};

const typeDefs = gql`
  # Comments in GraphQL strings (such as this one) start with the hash (#) symbol.

  # This "Status" type defines the queryable fields of the status of an api.
  type Status {
    code: Number
    message: String
  }

  # The "Query" type is special: it lists all of the available queries that
  # clients can execute, along with the return type for each. In this
  # case, the "status" query returns Status (defined above).
  type Query {
    status: Status
  }
`;

// The ApolloServer constructor requires two parameters: your schema
// definition and your set of resolvers.
const server = new ApolloServer({ typeDefs, resolvers });

// The `listen` method launches a web server.
server.listen().then(({ url }) => {
  console.log(`🚀  Server ready at ${url}`);
});
```

### Verification

Let's test this to see if it works. 
Run in a command line:
```
node server
```
Your server should be running at `http://localhost:4000`.

We normally don't use this but for demo purposes let's use the command line.
Run in a new tab or Window:

``` curl
curl --header "Content-Type: application/json" \
  --request POST \
  --data '{"query":"query { status { code message} }"}' \
  http://localhost:4000
```

What have we done:
1. All the requests to graphQL use POSTs methods under the hood.

2. We are requesting the data with a JSON payload (application/json)

3. You receive:
```
{"data":{"status":{"code":200,"message":"GraphQL status: OK"}}}
```

### What have I done?

In this section we configured a GraphQL server using Apollo server. 
GraphQL is typed and it uses a schema with types, that is, things you can query.
Every field needs to have a resolver that is just a function that is executed when we query that field. 
Fields and resolvers are combined to create a GraphQL schema.

If you have had any trouble getting this working, feel free to switch to branch: 03-configure-apollo-server-solution:

```
git checkout 03-setting-up-graphql-server-solution-u
```