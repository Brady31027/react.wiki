Agenda

* Organizing Redux
  * We can categorize the Redux related source files into 4 folders
    * Actions
      * expenses.js
      * filters.js
    * Reducers
      * expenses.js
      * filters.js
    * Store
      * configureStore.js
    * Selectors 
      * expenses.js
* Higher Order Component
  * HOC is a component which is used for rendering another component
  * Advantages
    * Re-use code
    * Rendering hijacking
    * Abstract states
    * Props manipulation
  * Basic example 
   ```javascript
    // basic component
    const BasicComp = (props) => {
        return (
            <div>
                <p>This is basic component: index {props.index}</p>
            </div>
        );
    }

    const wrappingFunction = (InputComp) => {
        // generate an anon HOC comp which will leverage the input basic component
        return (props) => {
            return (
                <div>
                    <p>This is wrapping component</p>
                    <InputComp {...props} />
                </div>
            );
        }
    }

    const WrappedComp = wrappingFunction(BasicComp); // generated HOC

    ReactDOM.render(<WrappedComp index={123} />, document.getElementById('app'));
   ```
* Connecting Store and Component with React-Redux
  * Use Provider and connect function to link React and Redux
    * Ref: https://react-redux.js.org/docs/introduction/quick-start 
  * Install 
   ```sh
    npm install react-redux@5.0.5
   ```
  * Usage
    * Import Provider in the root
     ```javascript
      import { Provider } from "react-redux";
     ```
    * Insert Provider to the render tag, so store can be passed to React app
     ```javascript
      ReactDOM.render(
          <Provider store={store}>
              <AppRouter />
          </Provider> , 
          document.getElementById('app'));
     ```
    * Use connect function to connect each component to the store
     ```javascript
      import React from 'react';
      import {connect} from 'react-redux';

      const Expenses = (props) => {
          return (
              <div>
                  <p>Expenses List:</p>
                  {
                      props.expenses.length
                  }
              </div>
          );
      }

      const mapStateToProps = (state) => {
          return {
              expenses: state.expenses
          };
      }

      export default connect(mapStateToProps)(Expenses);
     ```
* Rendering Individual Expenses
  * Design component for each expense
   ```javascript
    const Expense = (props) => (
        <div>
            <h3>{props.expense.desc}</h3>
            <p>{props.expense.amount} - {props.expense.createdBy}</p>
        </div>
    );

    export default Expense;
   ```
  * Combine Expense Component to Expense**s** Component
   ```javascript
    const Expenses = (props) => {
        return (
            <div>
                <p>Expenses List:</p>
                { props.expenses.length > 0 ?
                    <ul>
                    {
                        props.expenses.map((expense) => {
                            return <li key={expense.desc}><Expense expense={expense}/></li>
                        })
                    } 
                    </ul> :
                        <p>Empty List</p> 
                }
            </div>
        );
    }
   ```
* Controlled Input for Filters
  * Create an input for the user to enter the text filter
    * Use < input /> for the user to enter some text
    * Use **value** attribute to set the default value
    * Register **onChange** handler to bind to the *setTextFilter* action
     ```javascript
      const FilterText = (props) => {
          return (
              <div>
                  <input type="text" value={props.filters.text} onChange={(e) => {
                      props.dispatch(setTextFilter(e.target.value))
                  }}></input>
              </div>
          );
      }

      const mapStateToFilter = (state) => {
          return {
              filters: state.filters
          };
      }

      export default connect(mapStateToFilter)(FilterText);
     ```
* Remove Individual Expense
  * Use button to trigger the removal
   ```javascript
    const Expense = (props) => (
        <div>
            <h3>{props.expense.desc}</h3>
            <p>{props.expense.amount} - {props.expense.createdBy}</p>
            <button onClick={ () => {
                props.dispatch(removeExpense({id: props.expense.id}));
                }}>remove</button>
        </div>
    );

    export default connect()(Expense);
   ```
* Dropdown for Picking SortBy
  * Similar to < input /> tag, we use < select > <option ...> ... < option />< select /> tag here
  * Remember to set the value attribute and register the onChange handler
   ```javascript
    <select value={props.filters.sortBy} onChange={(e)=>{
       if (e.target.value === 'date') {
            props.dispatch(setSortByDate())
       } else {
            props.dispatch(setSortByAmount())
       }
    }}>
         <option value="date">sort by date</option>
         <option value="amount">sort by amount</option>
    </select>
   ```
* Creating Expense Add/Edit Form
  * Create a form to let user enter a new expense
   ```javascript
    <form>
        <input type="text" 
               placeholder="Description" 
               autoFocus="true" 
               value={this.state.desc} 
               onChange={(e) => {
                    const desc = e.target.value;
                    this.setState(() => ({ desc }));
        }}></input>

        <input type="number" 
               placeholder="Amount" 
               value={this.state.value} 
               onChange={(e)=>{
                    const amount = e.target.value;
                    if (amount.match(/^\d{1,}(\.\d{0,2})?$/)) {
                        this.setState(()=>({amount}));
                    }
        }}></input>

        <textarea placeholder="Note" 
                  value={this.state.note}
                  onChange={(e)=>{
                      const note = e.target.value;
                      this.setState(() => ({note}));
        }}></textarea>

        <button>submit</button>
    </form>
   ```
  * Note: The submit process is yet to implement!
* Setup a Date Picker
  * Install third party libs
    * Momentjs: https://momentjs.com/
     ```sh
      npm install moment@2.18.1
     ```
    * Airbnb Date Picker: https://github.com/airbnb/react-dates
     ```sh
      npm install react-addons-shallow-compare # required by react-dates
      npm install react-dates@12.7.0
     ```
  * Import
   ```javascript
    import moment from 'moment';
    import {SingleDatePicker} from 'react-dates';
    import 'react-dates/lib/css/_datepicker.css';
   ```
  * Implementation
   ```javascript
    <SingleDatePicker
        date={this.state.createdAt} // momentPropTypes.momentObj or null
        onDateChange={(createdAt) => this.setState({ createdAt })} // PropTypes.func.isRequired
        focused={this.state.focused} // PropTypes.bool
        onFocusChange={({ focused }) => this.setState({ focused })} // PropTypes.func.isRequired
        numberOfMonths={1}
        isOutsideRange={() => false}
        isDayBlocked={(day) => {
            if (day.format('L') === '11/03/2018') {
                return true;
            } else {
                return false;
            }
        }}
        isDayHighlighted={(day)=> {
            if (day.format('dddd') === 'Sunday') {
                return true;
            } else {
                return false;
            }
        }}
    />
   ```
* Wiring up Add Expense
  * Implement the function to add an expense via form submission
    * Pass a callback function from AddExpense component to ExpenseForm component
     ```javascript
      <ExpenseForm onSubmit={(expense)=>{
         props.dispatch(addExpense(expense));
         props.history.push('/');
      }} /> 
     ```
      * Remember to connect to Redux via connect()
       ```javascript
        export default connect()(AddExpensePage);
       ```
      * Since we don't have to pass Redux states to AddExpensePage Component, we don't have to mapStateToProps()
      * Call history.push( *path* ) to **transport the page** automatically
    * Form submit function
     ```javascript
      <form onSubmit={onSubmitHandler}>
     ```
    * Implement onSubmitHandler
     ```javascript
      this.props.onSubmit(
         {
             desc:   this.state.desc,
             amount: parseFloat(this.state.amount, 10) * 100,
             note:   this.state.note,
             createdAt:this.state.createdAt.valueOf()
         }
      );
     ```
* Wiring up Edit Expense
  * Design EditExpense Component
   ```javascript
    class EditExpense extends React.Component {
        constructor(props) {
            super(props);
        }
    
        render() {
            return (
                <div>
                    <ExpenseForm
                        expense={this.props.expense} 
                        onSubmit={(expense) => {
                            this.props.dispatch(editExpense(this.props.expense.id, expense));
                            this.props.history.push('/');
                        }}/>
                </div>
            );
        }
    }
    
    const mapStateToProps = (state, props) => {
        return {
            // obtain the expense object according to the id
            expense: state.expenses.find((expense) => {
                return expense.id === props.match.params.id;
            })
        }
    }
    export default connect(mapStateToProps)(EditExpense);
   ```
  * We re-use ExpenseForm here, so we have to modify the constructor in ExpenseForm
   ```javascript
    constructor(props) {
        super(props);
        
        this.state = {
            desc : this.props.expense.desc? this.props.expense.desc: '',
            amount : this.props.expense.amount? (this.props.expense.amount / 100).toString(): 0,
            note : this.props.expense.note? this.props.expense.note: '',
            createdAt : this.props.expense.createdAt? moment(this.props.expense.createdAt): moment() ,
            focused : false,
            error: ''
        };
    }
   ```
  * Move remove button from dashboard to edit page
   ```javascript
     <ExpenseForm
         expense={this.props.expense} 
         onSubmit={(expense) => {
             this.props.dispatch(editExpense(this.props.expense.id, expense));
             this.props.history.push('/');
     }}/>
     
     <button onClick={ () => {
         this.props.dispatch(removeExpense({id: this.props.expense.id}));
         this.props.history.push('/');
     }}>remove</button>
   ```
* Redux Dev Tools
  * https://github.com/zalmoxisus/redux-devtools-extension
  * Insert debugging code into createStore()
   ```javascript
    const getStore = () => {
        const store = createStore(
            combineReducers(
                { 
                    expenses: expensesReducer,
                    filters: filtersReducer
                }
            ),
            window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
        );
        return store;
    }
   ```
* Filtering by Dates
  * Ref-1
    * https://momentjs.com/docs/#/manipulating/start-of/ 
    * https://momentjs.com/docs/#/manipulating/end-of/
  * Change the default value of the filters Reducer
   ```javascript
    // filters reducer
    const FilterDefaultState = {
        text: "",
        sortBy: "amount",
        startDate: moment().startOf('month'),
        endDate: moment().endOf('month'),
    };
   ```
  * Implement DateRangePicker
    * DateRangePicker from "react-dates"
     ```javascript
      <DateRangePicker 
          startDate={this.props.filters.startDate}
          endDate={this.props.filters.endDate}
          onDatesChange={this.onDatesChange}
          focusedInput={this.state.focused}
          onFocusChange={this.onFocusChange}
          showClearDates={true}
          numberOfMonths={1}
          isOutsideRange={() => false}
      />
     ```
    * Implement onDateChange and onFocusChange callbacks
     ```javascript
      onDatesChange({ startDate, endDate }) {
        this.props.dispatch(setStartDate(startDate));
        this.props.dispatch(setEndDate(endDate));
      }
      onFocusChange(focused) {
        this.setState(() => ({ focused }));
      }
     ```
    * Bind onDateChange and onFocusChange, create "focused" state
     ```javascript
      constructor(props){
        super(props);
        this.state = {
            focused : null,
        }

        this.onDatesChange = this.onDatesChange.bind(this);
        this.onFocusChange = this.onFocusChange.bind(this);
      }
     ```
  * Ref-2
    * https://momentjs.com/docs/#/query/
  * Modify selector subject to date range
   ```javascript
    const filterData = (expenses, filters) => {
        return expenses.filter((expense) => {
            // ...
            const createdAtMoment = moment(expense.createdAt);
            const startDateMatched = filters.startDate ? 
                  filters.startDate.isSameOrBefore(createdAtMoment, 'day'): true;
            const endDateMatched = filters.endDate ? 
                  filters.endDate.isSameOrAfter(createdAtMoment, 'day') : true;
        
            return textMatched && startDateMatched && endDateMatched;
    }).sort((a, b) => {
       // ...
    }
   ```