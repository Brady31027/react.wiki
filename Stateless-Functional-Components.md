Agenda
  * State-less Functional Component
    * Modulize our counter app into several components and refine to stateless functional component
      * Title Component
        * Component based class
        ```javascript
         class Title extends React.Component {
             render(){
                 return (
                     <div>
                         <h1>This is Title</h1>
                     </div>
                 );
             }
         }
        ```
        * Stateless functional component
        ```javascript
         const Title = () => {
             return (
                 <div>
                     <h1>This is Title</h1>
                 </div>
             );
         }
        ```
      * Counter Component
        * Component based class
        ```javascript
         class Counter extends React.Component {
             render () {
                 return (
                     <div>
                          <p>count: {this.props.count} </p>
                     </div> 
                 );
             }
         }
        ```
        * Stateless functional component
        ```javascript
         const Counter = (props) => {
             return (
                 <div>
                     <p>count: {props.count} </p>
                 </div> 
            );
         }
        ```
      * Actions Component
        * Component based class
        ```javascript
         class Actions extends React.Component {
             render () {
                 return (
                      <div>
                          // callback here!
                          <button onClick={this.props.inc}>increase</button>
                          <button onClick={this.props.dec} >decrease</button>
                          <button onClick={this.props.res}>reset</button>
                      </div>
                 );
             }
         }
        ```
        * Stateless functional component
        ```javascript
         const Actions = (props) => {
             return (
                 <div>
                     <button onClick={props.inc}>increase</button>
                     <button onClick={props.dec} >decrease</button>
                     <button onClick={props.res}>reset</button>
                 </div>
             );
         }
        ```
      * Root Component
      ```javascript
       class App extends React.Component {
           constructor(props){
               super(props);
               this.state = {
                   count: 0,
               };
               this.increase = this.increase.bind(this);
               this.decrease = this.decrease.bind(this);
               this.reset = this.reset.bind(this);
           }
           increase(){
               this.setState((prevState) => {
                   return { count: prevState.count + 1 };
               });
           }
           decrease(){
               this.setState((prevState) => {
                   return {count: prevState.count - 1 }
               })
           }
           reset() {
               this.setState(() => {
                   return {count: 0};
               })
           }
           render () {
               return (
                   <div>
                       <Title />
                       <Counter count={this.state.count}/>
                       // pass function pointers to sub-component
                       <Actions inc={this.increase} dec={this.decrease} res={this.reset}/>
                   </div>
               );
           }
       }
      ```
      * Further refinement
      ```javascript
       //increase(){
       //    this.setState((prevState) => {
       //        return { count: prevState.count + 1 };
       //    });
       //}
       // Five lines reduces to three lines
       // Attention! Explicit return statement need an extra pair of parenthesis () wrapping the function body      
       increase(){
          this.setState((prevState) => ({ count: prevState.count + 1 }));
       }
      ```
  * Default Props Value
    * Use defaultProps method
    ```javascript
     const Title = (props) => {
         return (
             <div>
                 <h1>{props.title}</h1>
             </div>
         );
     }
     Title.defaultProps = {
         title: 'This is a default title'
     }
    ```
  * Removing Individual Item from a List
    * Implement callback function
    ```javascript
     deleteOption(optionToBeDel){
        this.setState((prevState) => ({
            options: prevState.options.filter((option) => {
                return option != optionToBeDel;
            })
        }))
     }
    ```
    * Pass callback function pointer to sub-component
    ```javascript
     <Options options={this.state.options} del={this.deleteOption} />
    ```
    * Trigger callback function with parameters
    ```javascript
     const Option = (props) => {
         return (
             <div>
                 <li>{props.option}</li>
                 // in order to pass "option" back to callback function, -
                 // we need to use arrow function instead of directly calling the callback
                 <button onClick={() => {
                     props.del(props.option);
                 }}>del</button>
             </div>
         );
     }
     const Options = (props) => {
         return (
             <div>
                 {props.options.length > 0 && <p>Show some options</p>}
                 <ul>
                 {
                     props.options.map((option) => { 
                         return <Option key={option} option={option} del={props.del}/> 
                     })
                 }
                 </ul>
             </div>
         );
     }
    ```
  * Lifecycle Methods
    * https://reactjs.org/docs/state-and-lifecycle.html
    ```javascript
      componentDidMount(){
          console.log('componentDidMount');
      }
      componentDidUpdate(prevProps, prevStates){
          console.log('componentDidUpdate');
          console.log(prevStates);
      }
      componentWillUnmount(){
          console.log('componentWillUnmount');
      }
    ```
  * Saving and Loading Data
    * Basic usage of localStorage
      * localStorage.setItem(key, value)
      * localStorage.getItem(key)
      * localStorage.removeItem(key)
    * Limitations of localStorage
      * Only works for string value data
    * Basic usage of JSON
      * JSON.stringify({JSON_EXPR})
      * JSON.parse(JSON_OBJ)
    * Example
    ```javascript
     componentDidMount() {
        const countStr = localStorage.getItem("count");
        const count = JSON.parse(countStr);
        this.setState((prevState)=>({count: count}));
     }
     componentDidUpdate(prevProps, prevStates) {
        if (prevStates.count != this.state.count) {
            const json = JSON.stringify(this.state.count);
            localStorage.setItem("count", json);
        }
     }
    ```