* React takes the responsibilities for front-end rendering -- View
* Developers have to choose suitable modules/APIs for internal function implementation
  * Use Fetch API as an example
  ```javascript
   import React, { Component } from 'react';

   class App extends Component {
      state = {
         data: null,
      };

      componentDidMount() {
         fetch('https://api.mydomain.com')
         .then(response => response.json())
         .then(data => this.setState({ data }));
      }

      render() {
         // ...
      }
    }

    export default App;
  ```