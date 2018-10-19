* Convention
  * Try not to use **var**
  * Try to use **const** by default unless variable needs to be overwritten
  * Although we can overwrite the data member inside a const object, at least we've revealed our intention.

```javascript
 import React, { Component } from 'react';

 class App extends Component {
   render() {
     const users = [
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