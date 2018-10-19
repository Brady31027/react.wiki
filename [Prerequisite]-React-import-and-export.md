* Supported since ES6
* Basic usage
```javascript
import React, { Component } from 'react';
import logo from './logo.svg';
import './App.css';
```
* Export naming objects such as variables, functions, modules
```javascript
const firstname = 'Robin';
const lastname = 'Wieruch';

export { firstname, lastname };
```
```javascript
import { firstname, lastname } from './file1.js';

console.log(firstname);
// output: Robin
```
* Import as alias
```javascript
import * as person from './file1.js'; // support alias

console.log(person.firstname);
// output: Robin
```
```javascript
// another example of import alias
import { firstname as username } from './file1.js';

console.log(username);
// output: Robin
```
* Default export
```javascript
const robin = {
  firstname: 'Robin',
  lastname: 'Wieruch',
};

// no need to use { ... }
export default robin;
```
```javascript
// after default export, developers can use alias directly -- rename
import developer from './file1.js';

console.log(developer);
// output: { firstname: 'Robin', lastname: 'Wieruch' }
```
* Export default and non-default (naming) objects as the same time
```javascript
const firstname = 'Robin';
const lastname = 'Wieruch';

const person = {
  firstname,
  lastname,
};

export {
  firstname,
  lastname,
};

export default person;
```
```javascript
import developer, { firstname, lastname } from './file1.js';
console.log(developer);
// output: { firstname: 'Robin', lastname: 'Wieruch' }
console.log(firstname, lastname);
// output: Robin Wieruch
```
* Export multiple variables
```javascript
export const firstname = 'Robin';
export const lastname = 'Wieruch';
```