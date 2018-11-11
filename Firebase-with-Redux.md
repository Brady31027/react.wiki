Agenda

* Async Redux Actions
  * Redux middleware
    * https://medium.com/@WendellLiu/redux-middleware%E5%A4%A7%E7%95%A5%E6%9E%B6%E6%A7%8B-ace7e646c929
  * Redux thunk
    * https://github.com/reduxjs/redux-thunk
    * https://medium.com/frochu/%E9%80%81%E8%AE%93%E4%BD%A0%E7%9A%84action%E8%83%BD%E4%BD%9C%E6%9B%B4%E5%A4%9A-redux-thunk-c07bc5488e48 
  * Install Redux Thunk
   ```sh
    npm install redux-thunk@2.2.0
   ```
  * Import Redux middleware, thunk, and compose (for redux debugging purpose)
   ```javascript
    import {createStore, combineReducers, applyMiddleware, compose} from 'redux';
    import thunk from 'redux-thunk';
   ```
  * Add middleware to store and remain the debugging capability
   ```javascript
    const getStore = () => {
        const store = createStore(
            combineReducers(
                { 
                    expenses: expensesReducer,
                    filters: filtersReducer
                }
            ), 
            composeEnhancer(applyMiddleware(thunk))
            // window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
        );
        return store;
    }
   ```
  * Re-use firebase utilities
    * Export firebase and database
     ```javascript
      firebase.initializeApp(config);
      const db = firebase.database();
      export {firebase, db as default};
     ```
  * Create an async add expense function
   ```javascript
    // it's a function, input param is an expense record
    export const asyncAddExpense = (expenseData = {}) => {
        // return a function as well
        return (dispatch) => {
            const {
                // spreading and set corresponding default values
                desc = '', 
                note = '', 
                amount = 0, 
                createdAt = 0
            } = expenseData;

            // encapsulate into expense
            const expense = {desc, note, amount, createdAt};
        
            // push to DB and dispatch to reducer
            database.ref('expenses').push(expense).then(() => {
                dispatch(addExpense(expense));
            }).catch((e) => {
                console.log("something went wrong", e);
            })
        }
    }
   ```
  * Simplify the sync add function action
   ```javascript
    export const addExpense = (expense) => {
        // return an object
        return {
            type: "ADD_EXPENSE",
            expense: expense
        };
    };
   ```
  * Change the caller in Component from sync call to async call
   ```javascript
    import {asyncAddExpense} from '../actions/expenses';

    const AddExpensePage = (props) => {
        return (
            <div>
                <ExpenseForm onSubmit={(expense)=>{
                    props.dispatch(asyncAddExpense(expense));
                    props.history.push('/');
                }} />        
            </div>
        );
    }
   ```
* Testing Async Redux Actions
* Create a Separate Test DB
* Heroku Env Variables
* Fetching Expenses
  * Create a temp loading page in root
   ```javascript
    ReactDOM.render(<p>Loading...</p>, document.getElementById('app'));

    store.dispatch(asyncFetchExpenses()).then(() => {
        ReactDOM.render(
            <Provider store={store}>
                <AppRouter />
            </Provider> , 
            document.getElementById('app'));
    }).catch((e) => {
        console.log("something went wrong", e);
    });
   ```
  * Implement async and sync fetching actions
   ```javascript
    // sync fetch call
    export const fetchExpenses = (expenses) => {
        return {
            type: "FETCH_EXPENSES",
            expenses: expenses
        }
    }

    // async fetch call
    export const asyncFetchExpenses = () => {
        // return a function
        return ( dispatch ) => {
            return database.ref('expenses').once('value').then((snapshot)=> {
                const expenses = [];
                snapshot.forEach(( item ) => {
                    expenses.push(item.val());
                });
                // call sync actions to modify the data in store
                dispatch(fetchExpenses(expenses));
            }).catch((e)=> {
                console.log('something went wrong', e);
            })
        }
    }
   ```
  * Create corresponding reducer
   ```javascript
    case 'FETCH_EXPENSES':
        return action.expenses;
   ```
* Remove Expense
* Update Expense