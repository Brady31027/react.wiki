* JS class
```javascript
 class Developer {
   constructor(firstname, lastname) {
     this.firstname = firstname;
     this.lastname = lastname;
   }

   getName() {
     return this.firstname + ' ' + this.lastname;
   }
 }

 var me = new Developer('AAA', 'BBB');
 console.log(me.getName());
```

* Use **extends** to inherit class
```javascript
 class Developer {
   constructor(firstname, lastname) {
     this.firstname = firstname;
     this.lastname = lastname;
   }
   getName() {
     return this.firstname + ' ' + this.lastname;
   }
 }

 class ReactDeveloper extends Developer {
   getJob() {
     return 'React Developer';
   }
 }

 var me = new ReactDeveloper('AAA', 'BBB');
 console.log(me.getName());
 console.log(me.getJob());
```javascript

* React class extends React.Component
```javascript
 import React, { Component } from 'react';

 class App extends Component {
   render() {
     return (
       <div>
         <h1>Welcome to React</h1>
       </div>
     );
   }
 }

 export default App;
```
```javascript
 import React, { Component } from 'react';

 class App extends Component {
   getGreeting() {
     return 'Welcome to React';
   }

   render() {
     return (
       <div>
         <h1>{this.getGreeting()}</h1>
       </div>
     );
   }
 }

 export default App;
```

* In react world, we prefer composition over inheritance, we should use inheritance from React official classes.