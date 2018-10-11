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
  * Lifecycle Methods
  * Saving and Loading Data