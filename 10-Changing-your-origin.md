_(This is going to be a bit more React focused part, but don't worry, if you need something ask me or some of our colleagues with React experience)_


We've been rendering services from a harcoded location. 
But we have a lovely API that can take search parameters. Also we have a nicely designed input field that allows the user to enter a location.
Let's use it to get live departures from a desired location.

### Read the input field

In the DepartingServices component we need to read the input value:

```js
<input onChange={(e) => originChanged(e.target.value)}
       value={origin}/>
```

We call the callback function passing the value from the input field.

### Keeping track of the input field value

We are going to use useState from React to update the state of our react component every time origin is changed.
We need to upgrade React to 16.8 that contains this nice api. Unfortunately this project was a bit out of day as off 22Nov 2019 so there are a bunch of dependencies needed to be upgraded on the Client side.

Please change your dependencies to:
```
"@apollo/react-hooks": "^3.1.3",
    "apollo-boost": "^0.4.4",
    "apollo-cache-inmemory": "^1.2.5",
    "apollo-client": "^2.6.4",
    "apollo-datasource-rest": "^0.6.9",
    "apollo-link": "^1.2.2",
    "apollo-link-http": "^1.5.4",
    "apollo-server": "^2.9.12",
    "classnames": "^2.2.6",
    "css-loader": "0.28.7",
    "graphql": "^14.5.8",
    "graphql-tag": "^2.9.2",
    "react": "^16.8.0",
    "react-apollo": "^3.1.3",
    "react-dom": "^16.8.0",
    "react-router": "^5.1.2",
    "react-router-dom": "^5.1.2"
```
Then run:
```
yarn
```

Also we are going to use a different way to run queries with apollo react hooks.

This is how the container looks like now:
```js
import React, {useState} from 'react';
import { useQuery } from '@apollo/react-hooks';
import { gql } from 'apollo-boost';

import DepartingServices from './departing-services';
import Spinner from '../loading';

const DepartingServicesContainer = () => {
  const [origin, setOrigin] = useState("EUS");
  const { loading, data } = useQuery(GET_DEPARTING_SERVICES_FROM, {
    variables: { origin },
  });
  
  if(loading) return <Spinner />;
  
  return <DepartingServices origin={origin}
                            data={data}
                            originChanged={(origin) => setOrigin(origin)}/>
};

const GET_DEPARTING_SERVICES_FROM = gql`
  query ($origin: String){
    departingServices(origin: $origin) {
      origin
      destination
      operator
      scheduledTime
      platform
      realTimeUpdate
    }
  }
`;

export default DepartingServicesContainer;
```

The function `useState` gives you two parameters:
- The value of the state property, origin.
- Function to update that property in the state. Call that function any time with a value and the state will change.
- The parameter is the initial state, in this case "WAT".

Also we use `useQuery` from React apollo hooks to run our query and pass the parameter of the origin. 
This is how we have changed the DepartingServices component:

```js
import React from 'react';

import DepartingService from './departing-service';
import './departing-services.css';

const DepartingServices = ({origin, data = {}, originChanged}) => {
  
  const {departingServices = []} = data;
  return (
    <div className="departing-services">
      <div className="departing-service-search">
        <label>Trains from...</label>
        <input onChange={(e) => originChanged(e.target.value)}
               value={origin}/>
      </div>
      <ul>
        {departingServices.map((service, index) => {
          return <DepartingService key={`service-${index}`}
                                   service={service}/>
        }, this)}
      </ul>
    </div>
  );
}

export default DepartingServices;
```

If there is no service available we just initialize with an empty array.

### Are you having some issues and want to move forward?

`git checkout -b 10-changing-your-origin-u`