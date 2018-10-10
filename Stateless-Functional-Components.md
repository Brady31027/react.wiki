Agenda
  * State-less Functional Component
    * Modulize our counter app into several components
      * Title Component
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
      * Counter Component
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
      * Actions Component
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
  * Default Props Value
  * Removing Individual Item from a List
  * Lifecycle Methods
  * Saving and Loading Data