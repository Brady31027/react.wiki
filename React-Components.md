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
    * Basic example
    ```javascript
     class Header extends React.Component {
        // "render" is a mandatory function for React Component!
        // it describes the JSX expressions for this component.
        render () {
            return (
                <div>
                    <p>Hello React Component</p>
                </div>
            );
        }
     }
     const template = (
         <Header />
     );
     ReactDOM.render(template, document.getElementById('app'));
    ```
    * We can create multiple Components in a file
    ```javascript
     class Header extends React.Component {
         render () {
             return (
                 <div>
                     <h1>Title</h1>
                 </div>
             );
         }
     }

      class ToDoList extends React.Component {
          render () {
             return (
                  <div>
                     <ul>
                         <li>item 1</li>
                         <li>item 2</li>
                         <li>item 3</li>
                      </ul>
                 </div>
             );
         }
      }

      class Action extends React.Component {
          render () {
              return (
                  <div>
                     <form>
                         <input type="text" name="option"></input>
                         <button>add option</button>
                     </form>
                     <button>pick one option</button>
                     <button>remove all</button>
                 </div>
             );
         }
     }

     const template = (
         <div>
             <Header />
             <ToDoList />
             <Action />
         </div>
     );

     ReactDOM.render(template, document.getElementById('app'));
    ```
  * Nesting Component
    * Components can be nested
    ```javascript
     // encapsulate const template to another class -- App
     class App extends React.Component {
        render() {
            return (
                <div>
                    <Header />
                    <ToDoList />
                    <Action />
                </div>
            );
         }
     }
     ReactDOM.render(<App />, document.getElementById('app'));
    ```
  * Component Props
    * props are similar to HTML attributes
    ```javascript
      // caller (parent)
      class App extends React.Component {
           render() {
               const title = "Prop Title"
                   return (
                       <div>
                           <Header title={title}/> // pass a prop to its child class
                           <ToDoList />
                           <Action />
                       </div>
                   );
          }
     }
   
     // callee -- child class
     class Header extends React.Component {
        render () {
            return (
                <div>
                    <h1>{this.props.title}</h1> // obtain the passing-in props
                </div>
            );
         }
     }
    ```
    * Refine our ToDoList component to ToDoList comp and ToDoItem comp
      * Before refinement
      ```javascript
       class ToDoList extends React.Component {
          render () {
              return (
                  <div>
                      <ul>
                          <li>item 1</li>
                          <li>item 2</li>
                          <li>item 3</li>
                      </ul>
                  </div>
              );
           }
       }
      ```
      * After refinement
      ```javascript
       class ToDoList extends React.Component {
           render () {
               let list = this.props.list;
               return (
                  <div>
                      <ul>
                      {
                          list.map((item, i) => {
                              return <ToDoItem item={item} key={i}/>
                          })
                      }
                     </ul>
                 </div>
              );
           }
       }

       class ToDoItem extends React.Component {
           render () {
              return (
                 <li>{this.props.item}</li>
              );
           }
       }
      ```
  * Events and Methods
    * How to create Component based event handler?
      * Add onClick handlers to the component
      ```javascript
       class Action extends React.Component {
          pickOption() {
              console.log('pick');
          }
          removeAllOption() {
              console.log('remove all');
          }
          render () {
              return (
                  <div>
                      <form>
                           <input type="text" name="option"></input>
                           <button>add option</button> // handle this later because we should use onSubmit here!
                      </form>
                      <button onClick={this.pickOption}>pick one option</button>
                      <button onClick={this.removeAllOption}>remove all</button>
                  </div>
               );
           }
       }
      ```
      * Add onSubmit handler for the form in the component
      ```javascript
       addOption(e) {
            e.preventDefault();
            let option = e.target.elements.option.value;
            console.log(`add ${option}`);
            e.target.elements.option.value = '';
       }
       ...
       // in the form
       <form onSubmit={this.addOption}>
            <input type="text" name="option"></input>
            <button>add option</button>
       </form>
      ```
  * Method Binding
    * Problem of losing binding in class instance
    ```javascript
     class ToDoList extends React.Component {
        getItemLength() {
            let len = this.props.list.length; // error: Cannot read property 'props' of undefined
            console.log(len);
        }
        render () {
            let list = this.props.list;
            return (
                <div>
                    <button onClick={this.getItemLength}>get item length</button>
                    <ul>
                    {
                        list.map((item, i) => {
                            return <ToDoItem item={item} key={i}/>
                        })
                    }
                    </ul>
                </div>
            );
         }
     }
    ```
    * Analysis
      * Example
      ```javascript
       const obj = {
          i : 123,
          get_i() {
             return this.i;
          }
       }
       console.log(obj.get_i()); // OK!

       const get_i_ptr = obj.get_i;
       console.log(get_i_ptr()); // NG! i is undefined
      ```
      * When we isolate the function from its context, we will lose the binding
      * Similarly, when we use { this.getItemLength }, getItemLength can't access the component context
    * Solution for the losing binding problem
      * inline binding
      ```javascript
       <button onClick={this.getItemLength.bind(this)}>get item length</button>
      ```
      * bind functions in constructor
      ```javascript
       constructor(props) {
           super(props);  // by inheriting the Comp (parent), we can access the Comp context
           this.getItemLength = this.getItemLength.bind(this); // bind instance function to the Comp context
       }
      ```
      * use arrow function inside the render function
  * Component States
    * Think about the non-state counter
    ```javascript
     class Counter extends React.Component {
        constructor (props) {
        super(props);
        this.count = 0;
     }
     render () {
        return (
            <div>
                <p>count: {this.count} </p> // since this.count is a instance variable, it won't trigger UI update!
                <button id="addOneId" className="addsOneClass" 
                    onClick={ ()=>{
                        this.count += 1;
                        console.log(this.count);
                    }}> 
                +1
                </button>
             </div> 
           );
        }
     }
     class App extends React.Component {
        render () {
          return (
              <Counter />
          );
        }
     }

     ReactDOM.render(<App />, document.getElementById('app'));
    ```
    * Use state to track the variable
    ```javascript
     constructor (props) {
        super(props);
        this.state = { // basically a JS obj
            count : 0,
        };
    ```
    * Use setState() to manipulate the state
    ```javascript
     <button id="addOneId" className="addsOneClass" 
         onClick={ ()=>{
             this.setState((prevState) => { // ( prev_state ) => { how_to_change }
                 return { // return a JS obj
                     count: prevState.count + 1,
                 };
             })
         }}> 
       +1
     </button>
    ```
  * Alternative setState Syntax
    * Directly pass the new state as a JS obj to setState
    ```javascript
      <button id="addOneId" className="addsOneClass" 
           onClick={ ()=>{
               // this.setState((prevState) => {
               //     return {
               //         count: prevState.count + 1,
               //     };
               // })
               this.setState({count: this.state.count += 1})
           }}> 
        +1
      </button>
    ```
    * This is an ASYNC way, so it is tricky. Avoid using this approach!
  * Summary
    * Component is basically class in React
    * Parent comp can pass props down to child comp
    * For child comp, props are read-only
    * Each comp can maintain its own states -- writable
    * When props & states are changed, UI will be updated (re-render)