* Basic usage
  * Legacy way
  ```javascript
   const users = this.state.users;
   const counter = this.state.counter;
  ```
  * New way
  ```javascript
   const { users, counter } = this.state;
  ```
* De-Reference is very useful for stateless component because we can de-reference props first
  * Legacy way
  ```javascript
   function Greeting(props) {
      return <h1>{props.greeting}</h1>;
   }
  ```
  * New way
  ```javascript
   function Greeting({ greeting }) {
      return <h1>{greeting}</h1>;
   }
  ```
* Spreading for rest destructuring
```javascript
const { users, ...rest } = this.state;
```