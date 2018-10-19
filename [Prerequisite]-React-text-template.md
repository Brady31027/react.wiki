* Supported since ES6
  * Legacy way
  ```javascript
   function getGreeting(what) {
     return 'Welcome to ' + what;
   }
   const greeting = getGreeting('JavaScript');
   console.log(greeting);
  ```

  * New way
  ```javascript
   function getGreeting(what) {
     return `Welcome to ${what}`;
   }
  ```