Goal
  * Understand React Components
    * Props
    * States
  * Example: https://github.com/Brady31027/react/tree/master/react-js/to-do-list/src 
***

Agenda
  * ES6 Class
    * A basic JS class
    ```javascript
     class Person {
     }
     const me = new Person();
    ```
    * Add a constructor to init the class with some arguments
    ```javascript
     class Person {
        constructor(name) {
            this.name = name;
        }
     }
     const me = new Person("Brady");
    ```
    * Add a function to the class -- member function
    ```javascript
     class Person {
        constructor(name) {
            this.name = name;
        }
        sayHello() {
            return `Hello! ${this.name}`;
        }
     }
     const me = new Person("Brady");
     console.log(me.sayHello()); // output: Hello! Brady
    ```
    * Use default arguments to prevent undefined data
    ```javascript
     class Person {
        constructor(name = 'Unknown') { // if there is no input arg, set to Unknown by default
            this.name = name;
        }
        sayHello() {
            return `Hello! ${this.name}`;
        }
     }
     const me = new Person();
     console.log(me.sayHello()); // output: Unknown
    ```
    * Inherit class from another class
    ```javascript
     class Person {
        constructor(name = 'Unknown') {
            this.name = name;
        }
        sayHello() {
            return `Hello! ${this.name}`;
        }
     }
     class Student extends Person {
         // currently empty
     }
     const me = new Student("Brady");
     console.log(me.sayHello()); // output: Hello! Brady
    ```
    * What if the divided class need a dedicated constructor? -- super
    ```javascript
     class Person {
        constructor(name = 'Unknown') {
            this.name = name;
        }
        sayHello() {
            return `Hello! ${this.name}`;
        }
     }
     class Student extends Person {
         constructor(name, major) {
             super(name);
             this.major = major;
         }
         sayHi(){
             return `Hi! ${this.name} is a ${this.major} student`;
         }
     }
     const me = new Student("Brady", "CS");
     console.log(me.sayHi()); // output: Hi! Brady is a CS student
    ```
  * Create a React Component
  * Nesting Component
  * Component Props
  * Events and Methods
  * Method Binding
  * Component States
  * Alternative setState Syntax
  * Summary