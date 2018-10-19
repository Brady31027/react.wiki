* For simple case, we can directly use variables inside render function
```javascript
import React, { Component } from 'react';

class App extends Component {
  render() {
    var greeting = 'Welcome to React';
    return (
      <div>
        <h1>{greeting}</h1>
      </div>
    );
  }
}

export default App;
```
* What if we have to display an array?
  * Use **map**
  ```javascript
   import React, { Component } from 'react';

   class App extends Component {
     render() {
       var users = [
         { name: 'Robin' },
         { name: 'Markus' },
       ];

       return (
         <ul>
           {users.map(function (user) {
             return <li>{user.name}</li>;
           })}
         </ul>
       );
     }
   }

   export default App;
  ```
  * A more decent way
  ```javascript
   import React, { Component } from 'react';

   class App extends Component {
     render() {
       var users = [
         { name: 'Robin' },
         { name: 'Markus' },
       ];

       return (
         <ul>
           {users.map(user => <li>{user.name}</li>)}
         </ul>
       );
     }
   }

   export default App;
  ```
* What if we don't want to list every element in the array? 
  * Use **filter** to conditionally display the elements we want
  ```javascript
   import React, { Component } from 'react';

   class App extends Component {
     render() {
       var users = [
         { name: 'Robin', isDeveloper: true },
         { name: 'Markus', isDeveloper: false },
       ];

       return (
         <ul>
           {users.filter(user => user.isDeveloper).map(user => <li>{user.name}</li>)
           }
         </ul>
       );
     }
   }

   export default App;
  ```