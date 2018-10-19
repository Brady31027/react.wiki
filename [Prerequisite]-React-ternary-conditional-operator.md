* By a?b:c
```javascript
 import React, { Component } from 'react';
 
 class App extends Component {
   render() {
     const users = [
       { name: 'Robin' },
       { name: 'Markus' },
     ];

     const showUsers = false;

     return (
       <div>
         {
           showUsers ? (
             <ul>
               {users.map(user => <li>{user.name}</li>)}
             </ul>
           ) : (
            null
           )
         }
       </div>
     );
   }
 }
 export default App;
```

* By &&
```javascript
 import React, { Component } from 'react';

 class App extends Component {
   render() {
     const users = [
       { name: 'Robin' },
       { name: 'Markus' },
     ];

     const showUsers = false;

     return (
       <div>
         {
           showUsers && (
             <ul>
               {users.map(user => <li>{user.name}</li>)}
             </ul>
           )
         }
       </div>
     );
   }
 }

 export default App;
```

* And of course we can use function to determine which contents to render