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
  * Third party source: https://github.com/reactjs/react-modal 
  * Install
   ```sh
    npm install react-modal@2.2.2
   ```
  * Usage
    * Create a component for the modal -- OptionModal.js
    * Import 3rd party component in OptionModal.js
     ```javascript
      import Modal from 'react-modal';
     ```
    * Import OptionModal.js in root component;
     ```javascript
      import OptionModal from './components/OptionModal';
     ```
    * Implement a simple modal
     ```javascript
      const OptionModal = (props) => {
        return (
          <Modal
            isOpen={!!props.selectedOption}
            contentLabel="Example Modal"
          >
            <h3>Selected Option</h3>
            {props.selectedOption && <p>{props.selectedOption}</p>}
            <button onClick={()=>{props.unpick();}}> OK</button>
          </Modal>
        );
      }
     ```
    * Use a state to track the modal content
     ```javascript
      this.state = {
          count: 0,
          options: ['item1', 'item2', 'item3'],
          selectedOption: undefined,
      };
     ```
    * Pass the state to OptionModal component as a prop
     ```javascript
      <OptionModal selectedOption={this.state.selectedOption}/>
     ```
    * Trigger and dismiss modal
     ```javascript
      // in app.js
      pickOption() {
        const index = Math.floor(Math.random() * this.state.options.length);
        this.setState(() => ({selectedOption: this.state.options[index]}));
      }
      unpickOption() {
        this.setState(()=>({selectedOption: undefined}));
      }
      // ...
      <OptionModal selectedOption={this.state.selectedOption} unpick={this.unpickOption}/>
     ```
    * Polish modal -- dismiss modal when user click the background -- onRequestClose attribute
     ```javascript
      <Modal
          isOpen={!!props.selectedOption}
          contentLabel="Example Modal"
          onRequestClose={props.unpick}
      >
     ```
  
* Refactoring Stateless Component