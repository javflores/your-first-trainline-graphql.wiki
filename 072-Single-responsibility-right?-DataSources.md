This is looking awesome!

I know what you are thinking... that `index.js` file, mate it is getting really messy.
At the moment is doing many responsibilities:
- Entry point to our graphql endpoint.
- Building the schema and putting together the resolvers.
- Getting data from the realtime api.

As we are great devs, we don't compromise in quality, not even today! Time to follow our solid principles, let's move different responsibilities to different places.
You could move the responsibility of fetching data to a new file.
But one of the great things with Apollo is that provides a default way to fetch data from sources, Datasources.

> Data sources are classes that encapsulate fetching data from a particular service, with built-in support for caching, deduplication, and error handling. You write the code that is specific to interacting with your backend, and Apollo Server takes care of the rest.

There are multiple types of Datasources that we can use. One of the is RESTDataSource, simple package that is responsible for fetching data from a given REST API. We won't need superagent anymore!

1. To get started, install the REST data source package:
```js
yarn add apollo-datasource-rest
```

2. Let's create a new folder `data-sources` and add a file `server/data-sources/departing-services.js`.
2. In that, let's add the following code:

```js
const { RESTDataSource } = require('apollo-datasource-rest');

class DepartingServices extends RESTDataSource {
  constructor() {
    super();
    this.baseURL = 'https://realtime.thetrainline.com/';
  }
  
  async getDepartures() {
    return this.get('departures/wat');
  }
}

module.exports = DepartingServices;
```

Very similar to the code before but we use apollo rest data source.

3. In the main index file we integrate the datasource in the server definition:
```js
const server = new ApolloServer({
  typeDefs,
  resolvers,
  dataSources: () => {
    return {
      departingServices: new DepartingServices()
    };
  },
});
```

4. The dataSources will be available as an input parameter to the resolvers, this is how we change it:
```js
const resolvers = {
  Query: {
    status: () => ({
      code: 200,
      message: "GraphQL status: OK"
    }),
    departingServices: async (_source, _args, { dataSources }) => getDepartingServicesResolver(dataSources)
  }
};
```

5. And we can use the datasource in the resolver:
```js
const getDepartingServicesResolver = async (dataSources) => {
  const departures = await dataSources.departingServices.getDepartures();
  return departures.services.map((service) => {
    return {
      origin: 'WAT',
      destination: readDestination(service),
      operator: service.serviceOperator
    };
  });
};
```

⚠️ remember to remove superagent from package.json, we don't need it anymore!

### Struggling?

No problem! Here is the final solution `072-refactor-type-u`