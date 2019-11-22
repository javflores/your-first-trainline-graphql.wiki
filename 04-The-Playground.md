One of the key benefits of GraphQL is the tooling. 
One of the best ones is the Playground.
In Rest apis there are tools like Swagger or RAML to document APIs but it is something that doesn't come _out off the box_.

Since in Graphql there is the schema that documents the api, GraphiQL uses it to create a graphical interactive IDE where not only you can learn the API but also you can test the retrieval of the data before consuming it.
This is the Playground documentation for the Github api: https://developer.github.com/v4/explorer/

In this section, we are going to explore the Playground with our Trainline api.
In the past one used to have to install a separate npm package and setup a couple of things.
The beauty of the last version of Graphql is that when you use apollo server in the browser, it automatically opens the Playground, so nothing to install.

### Verification:

To test this, open your browser and go to: `http://localhost:4000`


In the left column we write the same query that we used before:
```json
{
  status {
    code
    message
  }
}
```

Run the query by pressing the play button and the result will appear on the right.
Also, you can visit the entire API documentation if you expand the Docs button on the right.
