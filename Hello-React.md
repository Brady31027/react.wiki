### Hello React
Goal
* Build a todo list app without React Components
* https://github.com/Brady31027/react/tree/master/react-js/to-do-list/src 
* https://github.com/Brady31027/react/blob/master/react-js/to-do-list/src/playground/counter-example.js

***
Agenda

* Setting up a web server
  * Create a simple HTML page
    * note 1: filename is index.html
    * note 2: file path is app_root/public/index.html
  ```html
    <!DOCTYPE html>
    <html>
      <head>
        <meta charset="UTF-8">
        <title> Section 2 </title>
      </head>
      <body>
         This is Section 2
      </body>
    </html>
  ```
  * Install live-server
  ```sh
    yarn global add live-server
  ```
  or on Windows
  ```sh
   npm install -g live-server
  ```
  * Run HTML code via live-server
    * cd to app root
    * launch live-server
    ```sh
      live-server public/
    ```
* Hello React
  * Use CDN to link to React
  ```html
     <!-- use CDN -->
     <script src="https://unpkg.com/react@16.0.0/umd/react.development.js"></script>
     <script src="https://unpkg.com/react-dom@16.0.0/umd/react-dom.development.js"></script>
     <!-- local JS -->
     <script src="/scripts/app.js"></script>
  ```
  * Create JSX template for rendering
  ```html
   var template = <p>This is JSX expression</p>;
  ```
  * Bind JSX to a specific element such as div in HTML
  ```html
   <!-- in index.html -->
   <div id="app_root"></div>
  ```
  ```javascript
   // in app.js
   ReactDOM.render(template, document.getElementById('app_root'));
  ```
  * Since the browser can't recognize JSX, we will encounter Syntax error 
    * Use Babel to do the JSX translation
    * Otherwise we have to use the old fashion way -- React.createElement(...)
   
* Setting up Babel
  * Install Babel CLI
  ```sh
   yarn global add babel-cli@6.24.1
  ```
  or on Windows
  ```sh
   npm install -g babel-cli@6.24.1
  ```
  * Generate package.json to manage the leveraged packages
  ```sh
   yarn init
  ```
  * Contents of package.json
  ```json
   {
     "name": "Section2",
     "version": "1.0.0",
     "description": "online course notes",
     "main": "index.js",
     "author": "Brady",
     "license": "MIT"
   }
  ```
  * Install Babel presets including react plugin and env plugin
  ```sh
   yarn add babel-preset-react@6.24.1 babel-preset-env@1.5.2
  ```
  * Now the contents of packages will become as follows
  ```json
   {
    "name": "Section2",
    "version": "1.0.0",
    "description": "online course notes",
    "main": "index.js",
    "author": "Brady",
    "license": "MIT",
    "dependencies": {
      "babel-preset-env": "1.5.2",
      "babel-preset-react": "6.24.1"
    }
   }
  ```
  * Move app.js to <app_root>/src/
  * Use Babel to translate app.js
  ```sh
   babel src/app.js --out-file=public/scripts/app.js --presets=env,react
  ```
  * We can add --watch argument to fulfill the dynamic translation
  ```sh
    babel src/app.js --out-file=public/scripts/app.js --presets=env,react --watch
  ```
  * Launch live-server in another terminal console
* Exploring JSX
  * Rule: we can only have one root element
    * Example: 
    ```javascript    
     var template = <p>This is JSX expression</p><p>haha</p>; // (NG)
    ```
    ```javascript
     var template = <div><p>This is JSX expression</p><p>haha</p></div>; // (OK)
    ```
  * We can use multiple lines to declare our JSX template
    * Example:
    ```javascript
     var template = 
       <div>
         <p> This is JSX expression </p>
         <p> haha </p>
       </div>;
    ```
  * To make our template more readable, we can use () to enclose our template
    * Example:
    ```javascript
     var template = (
        <div>
            <p> This is JSX expression </p>
            <p> haha </p>
        </div>
    );
    ```
* JSX Expression
  * Inject variables to JSX template
    * One-way binding: { var }
    ```javascript
      var data = {
       title: "This is JSX expr",
       desc: "This is some info",
      };
      var template = (
        <div>
          <h2> {data.title} </h2>
          <p> {data.desc} </p>
          <ol>
            <li>Item one</li>
            <li>Item two</li>
          </ol>
       </div>
     );
    ```
* Conditional Rendering in JSX
  * By function
    * Example:
    ```javascript
     function getTitle(title) {
        if (title) {
            return title;
        } else {
            return "No Title";
        }
     }
     var template = (
        <div>
         <h2> {getTitle(data.title)} </h2>
        </div>
     );
    ```
  * By ternary conditional operator (?:)
    ```javascript
     var template = (
        <div>
            <p> {data.desc? data.desc: 'no desc'} </p>
        </div>
     );
    ```
  * By AND operator
    ```javascript
     var template = (
        <div>
            <p> {data.zipcode == 12345 && 'valid ragion'}</p>
        </div>
     );
    ```
* ES6: const and let
  * "Var", "Let", and "Const" are all function scoping
    * Example:
    ```javascript
      function getName() {
        var name = '123';
        return name;
      }
      getName();
      console.log("Name:"+name); // output: Name:
    ``` 
  * What is bad for using "var"?
    * Variable redefinition
      * Example:
      ```javascript
       var name = "123";
       var name = "456";
       console.log('name', name); // output: name 456
      ```
    * No block scoping (such as for-loop and if-statement)
      * Example:
      ```javascript
       var name = "123 456";
       if (name) {
         var firstName = name.split(" ")[0];
       }
       console.log("first name:"+firstName); // output: first name:123
      ```
  * How "let" and "const" are gonna solve variable redefinition?
    * Example:
      ```javascript
       let name = "123";
       let name = "456";
       console.log('name', name); // output: Duplicate declaration "name"
      ```
  * How "let" and "const" are gonna address block scoping?
    * Example:
    ```javascript
     var name = "123 456";
     if (name) {
        let firstName = name.split(" ")[0];
     }
     console.log("first name:"+firstName);
     // output: Uncaught ReferenceError: firstName is not defined
    ```
  * What is "const" for?
    * Example:
    ```javascript
      const name = "123";
      name = "456";
      console.log('name', name); //output: "name" is read-only
    ```
* ES6: Arrow Functions
  * Traditional function declaration & implementation
  ```javascript
   const square = function(x) {
     return x * x;
   }
  ```
  * Modify to arrow function
  ```javascript
   const square2 = (x) => {
     return x * x;
   }
  ```
  * A more simple syntax
  ```javascript
   const square3 = (x) => x * x;
  ```
  * Characteristics of using arrow function
    * No more "arguments" keyword
    ```javascript
     const add = function(a, b) {
       console.log(arguments); // check input arguments
       return a + b;
     }
     console.log(add(1, 2, 3)); // output: 3
    ```
    ```javascript
     const add2 = (a, b) => {
        console.log(arguments); // arguments is not defined
        return a + b;
     }
     console.log(add2(1, 2, 3));
    ```
    * "this" is not bound to arrow function
      * An OK example by using traditional function
      ```javascript
       const user = {
         name: '123', 
         hobits: ['surfing', 'music', 'coding'],
         printHobits: function() {
             this.hobits.forEach( function(hobit) {
                 console.log(hobit);
             });
         }
       };
       user.printHobits(); // output: surfing music coding
      ```
      * A NG example by using traditional function and "this" keyword
      ```javascript
       const user = {
         name: '123', 
         hobits: ['surfing', 'music', 'coding'],
         printHobits: function() {
             console.log(this.name); // output: 123
             this.hobits.forEach( function(hobit) {
                 // because the current context is bounded by another function, we can't use this.name - 
                 // unless we copy the context to this scope -- see next example!
                 // another solution is to change the inside function to arrow function!
                 console.log(this.name); // Cannot read property 'name' of undefined
                 console.log(hobit);
             });
         }
      };
      user.printHobits();
      ```
      * A workaround to access "this" by copying it to "that"
      ```javascript
       const user = {
          name: '123', 
          hobits: ['surfing', 'music', 'coding'],
          printHobits: function() {
              console.log(this.name);
              var that = this;
              this.hobits.forEach( function(hobit) {
                  console.log(that.name); // output: 123
                  console.log(hobit);
              });
          }
       };
       user.printHobits();
      ```
      * A workaround to access "this" by using arrow function
      ```javascript
       const user = {
           name: '123', 
           hobits: ['surfing', 'music', 'coding'],
           printHobits: function() {
              this.hobits.forEach( (hobit) => { // use arrow function!
                  console.log(this.name);
                  console.log(hobit);
              });
           }
       };
       user.printHobits();
      ```
      * Refine our code
      ```javascript
       const user = {
         name: '123', 
         hobits: ['surfing', 'music', 'coding'],
         printHobits() { // Don't have to use function_name: function () { ...} !
             console.log(this.name);
             this.hobits.forEach( (hobit) => {
                 console.log(this.name);
                 console.log(hobit);
             });
          }
       };
       user.printHobits();
      ```
      * Use "map" function to translate each elements in the array and return a new array
      ```javascript
       const user = {
          name: '123', 
          hobits: ['surfing', 'music', 'coding'],
          printHobits() {
              console.log(this.name);
              // use map instead of forEach
              // and of course we can make it shorter by using -
              // const hobitList = this.hobits.map( (hobit) => hobit);
              const hobitList = this.hobits.map( (hobit) => {
                  return hobit;
              });
              return hobitList;
           }
       };
       console.log(user.printHobits());
      ```
* Events and Attributes
  * Create a button and a count variable
  ```javascript
    let count = 0;
    var template = (
        <div>
            <p>count: {count} </p>
            <button id="addOneId" className="addsOneClass">+1</button>
        </div>
    );
  ```
  * Create a click event listener and attach to the button
  ```javascript
    <button id="addOneId" className="addsOneClass" 
            onClick={ ()=>{
                count += 1;
                console.log(count);
            }}> 
            +1
    </button>
  ``` 
* Data Binding -- Bind your data to the UI
  * Re-render the counter without using "state" -- Encapsulate template into a function
  ```javascript
    let count = 0;
    const updateUi = () => {
        var template = (
            <div>
                <p>count: {count} </p>
                <button id="addOneId" className="addsOneClass" 
                    onClick={ ()=>{
                        count += 1;
                        updateUi(); // update the template itself
                    }}> 
                 +1
                </button>
            </div>
        );
        ReactDOM.render(template, document.getElementById('app'));
    }
    updateUi();
  ```
* Forms and Inputs
  * Create a form and attach a input column and a button to it
  ```javascript
    const template = (
        <div>
            <form>
                <input type="text" name="identifier"></input>
                <button>submit</button>
            </form>
        </div>
    );
  ```
  * Attach an event handler to the form
  ```javascript
   const onSubmitHandler = (e) => {
        e.preventDefault(); // prevent default full-page refresh
        const content = e.target.elements.identifier.value; // obtain input value
        e.target.elements.identifier.value = ''; // refresh the input column
        console.log(content);
   }
   const template = (
        <div>
            <form onSubmit={onSubmitHandler}>
                <input type="text" name="identifier"></input>
                <button>submit</button>
            </form>
        </div>
   );
  ```
* Arrays in JSX
  * Display an array
  ```javascript
   let toDoList = ['item 1', 'item 2', 'item 3'];
   <ul>
        {
            toDoList.map( (item, i) => {
                return <li key={i}> {item} </li>
            })
        }
   </ul>
  ```
  * Add an element to the array
  ```javascript
   let toDoList = ['item 1', 'item 2', 'item 3'];
   const onSubmitHandler = (e) => {
       e.preventDefault(); // prevent default full-page refresh
       const content = e.target.elements.identifier.value; // obtain input value
       e.target.elements.identifier.value = ''; // refresh the input column
       toDoList.push(content); // add a new element to the array
       updateUi();
   }
  ```
  * Remove all elements from an array
  ```javascript
   <button onClick={() => {
                toDoList = [];
                updateUi();
              }}>
      remove all
   </button>
  ```
* Picking an element from an array
  * Algorithm be like: select a random number from [0, 1), multiply by the length of the array, and do the floor
  * Example:
  ```javascript
   const onPickHandler = () => {
      const randomNum = Math.random(); // [0, 1)
      const index = Math.floor(toDoList.length * randomNum);
      const element = toDoList[index];
      console.log(element);
   }
  ```
