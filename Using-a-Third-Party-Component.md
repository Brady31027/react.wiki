Agenda

* Passing Children to Component
  * Problem
   ```javascript
    class App extends React.Component {
        render() {
            return (
                <div>
                    <p>Title</p>
                    {
                       // TODO: How we are gonna insert JSX here? 
                    }
                    <p>Footer</p>
               </div>
            );
        }
    }
    ReactDOM.render(<App />, document.getElementById('app'));
   ```
  * By props
   ```javascript
    const content = (
        <div>
            <p>Hello</p>
            <p>Contents</p>
        </div>
    );

    class App extends React.Component {
        render() {
            return (
                <div>
                    <p>Title</p>
                    { this.props.content }
                    <p>Footer</p>
                </div>
            );
        }
    }
    ReactDOM.render(<App content={content}/>, document.getElementById('app'));
   ```
  * By inline JSX -- props.**children**
   ```javascript
    class App extends React.Component {
        render() {
            return (
                <div>
                    <p>Title</p>
                    {this.props.children}
                    <p>Footer</p>
                </div>
            );
        }
    }
    ReactDOM.render(<App><p>Hello</p><p>Inline Contents</p></App>, document.getElementById('app'));
   ```
* Setup React Modal
* Refactoring Stateless Component