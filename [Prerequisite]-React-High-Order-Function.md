* High Order Function (HOF) is a function which returns another function
* Basic example
  * Before applying HOF
  ```javascript
   import React, { Component } from 'react';

   class App extends Component {
     state = {
       query: '',
     };

     onChange = event => {
       this.setState({ query: event.target.value });
     }

     render() {
       const users = [
         { name: 'Robin' },
         { name: 'Markus' },
       ];

       return (
         <div>
           <ul>
             {users.filter(user => this.state.query === user.name).map(user => <li>{user.name}</li>)
             }
           </ul>
           <input
             type="text"
             onChange={this.onChange}
           />
         </div>
       );
     }
   }

   export default App;
  ```
  * Extract function from the class (NG) -- because this is undefined outside the class
  ```javascript
   import React, { Component } from 'react';

   function doFilter(user) {
     return this.state.query === user.name;
   }

   class App extends Component {
     // ...
     render() {
       const users = [
         { name: 'Robin' },
         { name: 'Markus' },
       ];

       return (
         <div>
           <ul>
             {users.filter(doFilter).map(user => <li>{user.name}</li>)
             }
           </ul>
           <input
             type="text"
             onChange={this.onChange}
           />
         </div>
       );
     }
   }

   export default App;
  ```
  * Fixed the above error by using HOF
  ```javascript
   import React, { Component } from 'react';

   function doFilter(query) {
     return function (user) {
       return this.state.query === user.name;
     }
   }

   class App extends Component {
     // ...
     render() {
       const users = [
         { name: 'Robin' },
         { name: 'Markus' },
       ];

       return (
         <div>
           <ul>
             {users.filter(doFilter(this.state.query)).map(user => <li>{user.name}</li>)
             }
           </ul>
           <input
             type="text"
             onChange={this.onChange}
           />
         </div>
       );
     }
   }

   export default App;
  
   const doFilter = query => user =>
     this.state.query === user.name;
```
