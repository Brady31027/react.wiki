* Supported since ES6
  * Legacy way
  ```javascript
   function getGreeting() {
     return 'Welcome to JavaScript';
   }
  ```
  * New way
  ```javascript
   const getGreeting = () => {
     return 'Welcome to JavaScript';
   }
  ```
  * Arrow function without body and then implicitly return
  ```javascript
   const getGreeting = () => 'Welcome to JavaScript';
  ```
* How we gonna use arrow function in React
  * As React component -- stateless component
    * Legacy way
    ```javascript
      function (props) {
        return view; // treated as render() { return view; }
      }
    ```
    * New way
    ```javascript
     // example
     function Greeting(props) {
       return <h1>{props.greeting}</h1>;
     }
    ```
    * New way without body and then implicitly return
    ```javascript
     const Greeting = (props) => <h1>{props.greeting}</h1>
    ```
  * As methods in a component
    * Legacy way
    ```javascript
     class Counter extends Component {
       constructor(props) {
         super(props);
         this.state = {
           counter: 0,
         };
         this.onIncrement = this.onIncrement.bind(this);
         this.onDecrement = this.onDecrement.bind(this);
       }

       onIncrement() {
         this.setState(state => ({ counter: state.counter + 1 }));
       }

       onDecrement() {
         this.setState(state => ({ counter: state.counter - 1 }));
       }

       render() {
         return (
           <div>
             <p>{this.state.counter}</p>
             <button onClick={this.onIncrement} type="button">Increment</button>
             <button onClick={this.onDecrement} type="button">Decrement</button>
           </div>
         );
       }
     }
     ```
    * New way
    ```javascript
     class Counter extends Component {
       state = {
         counter: 0,
       };

       onIncrement = () => {
         this.setState(state => ({ counter: state.counter + 1 }));
       }

       onDecrement = () => {
         this.setState(state => ({ counter: state.counter - 1 }));
       }

       render() {
         return (
           <div>
              <p>{this.state.counter}</p>
              <button onClick={this.onIncrement} type="button">Increment</button>
              <button onClick={this.onDecrement} type="button">Decrement</button>
           </div>
         );
       }
     }
    ```
    * By using arrow function, we don't have to bind these member functions in the constructor
    * Limitation: no props passing in
    * If there is no state in a component, stateless component via arrow function is preferred.
