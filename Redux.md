Agenda
* What is Redux
  * Redux is a state management tool which is very useful when the relationship between every component is complicated
    * It's not easy to control the data flow by using states and props
    * If there is a state pool which can store every state, things will be much more convenient
  * Three principles of Redux
    * Single source of truth
      * The state of your whole application is stored in an object tree within a single store
    * State is read-only
      * The only way to change the state is to emit an action which is an object describing what happened
    * Changes are made with pure functions
      * To specify how the state tree is transformed by actions, you write pure reducers
* Setup Redux
  * Reference: https://redux.js.org/
  * Create playground/redux-101.js to test
    * Need to change webpack.config.js
     ```javascript
      entry: './src/playground/redux-101.js'
     ```
  * Install
   ```sh
    npm install redux@3.7.2
   ```
  * Create a store to keep tracking the states
   ```javascript
    import {createStore} from 'redux';

    // state is init with {count: 0}
    const store = createStore((state = {count: 0}) => {
        return state;
    });

    console.log(store.getState()); // {count: 0}
   ```
* Dispatch Actions
  * Action is the only way to change the states in redux store
  * We can use store.dispatch to emit an action and handle the corresponding state changes in store
   ```javascript
    const store = createStore((state = {count: 0}, action) => {
        if (action.type === "INC") {
            // return an obj
            return {
                count: state.count + 1
            };   
        } else {
            return state;
        }
    });

    console.log(store.getState()); // {count: 0}
    store.dispatch({type: "INC"}); // send an action
    console.log(store.getState()); // {count: 1}
   ```
  * We can use switch ... case expression to refine our code
   ```javascript
    const store = createStore((state = {count: 0}, action) => {
        switch (action.type) {
            case "INC":
                return {
                    count: state.count + 1
                };
            case "DEC":
                return {
                    count: state.count - 1
                };
            case "RES":
                return {
                    count: 0
                };
            default:
                return state;
        }
    });

    console.log(store.getState()); // 0
    store.dispatch({type: "INC"});
    store.dispatch({type: "INC"});
    store.dispatch({type: "INC"});
    console.log(store.getState()); // 3
    store.dispatch({type: "DEC"});
    console.log(store.getState()); // 2
    store.dispatch({type: "RES"});
    console.log(store.getState()); // 0
   ```
* Subscribe and Dynamic Actions
  * From the above example, we use store.getState() to dump the updated states
    * If the state is changed frequently, we need to call getState() multiple times -- ANNOYING!
  * A better approach is to subscribe the states, once the state is changed, we will get notification
   ```javascript
    store.subscribe(() => {
        console.log(store.getState());
    });
   ```
  * If we want to unsubscribe the updates, call it twice
   ```javascript
    const unsubscribe = store.subscribe(() => {
        console.log(store.getState());
    });

    store.dispatch({type: "INC"});
    store.dispatch({type: "INC"});
    store.dispatch({type: "INC"});
    store.dispatch({type: "DEC"});

    unsubscribe();

    store.dispatch({type: "RES"}); // we won't get this updates
   ```
  * How to pass parameters to store (or reducer)
   ```javascript
    switch (action.type) {
        case "INC":
            const increaseBy = action.increaseBy? action.increaseBy: 1;
            return {
                count: state.count + increaseBy
            };
        // ...
    }
    // ...
    store.dispatch({type: "INC"}); // 1
    store.dispatch({type: "INC", increaseBy: 100}); // 101
   ```
* ES6 Object Destructuring
  * [Recap](https://github.com/Brady31027/react/wiki/%5BPrerequisite%5D-React-dereference-and-spread)
  * Destruct data in the same level
   ```javascript
    const AAA = {
        first_name: 'AAA',
        last_name: 'BBB',
        body_spec: {
            height: 180,
            weight: 80 
        }
    };
    const {first_name, last_name} = AAA;
    const {height, weight} = AAA.body_spec;

    console.log(`${first_name} ${last_name} is ${height} ${weight}`); // AAA BBB is 180 80
   ```
  * Rename after destructuring
   ```javascript
    const {first_name: fName, last_name: lName} = AAA;
   ```
  * Set default value for destructuring
   ```javascript
    const {first_name = "Unknown", last_name: lName} = AAA;
   ```
  * Combine rename and default value together
   ```javascript
    const {first_name: fName = "Unknown", last_name: lName} = AAA;
   ```
* ES6 Array Destructuring
  * Destruct in order
   ```javascript
    const AAA = ['1', '2', '3', '4', '5'];
    const [first, second, third, fourth, fifth] = AAA;
    console.log(`${second} ${fourth}`); // 2 4

    const [, , third2, , fifth2] = AAA;
    console.log(`${third2} ${fifth2}`); // 3 5
   ```
  * Set default value after destructuring
   ```javascript
    const AAA = ['1', '2', '3', '4', '5'];
    const [, , , , , sixth = '6'] = AAA;
    console.log(`${sixth}`); // 6
   ```
* Spreading Objects
  * Install
   ```sh
    npm install babel-plugin-transform-object-rest-spread
   ```
  * Modify .babelrc
   ```javascript
    {
      "presets": ["env", "react"],
      "plugins": [
          "transform-object-rest-spread"
      ]
    }
   ```
  * Usage
   ```javascript
    const user = {
        name: 'aaa',
        age: 30,
        gender: 'male'
    }
    console.log({...user});
   ```
  * Overwrite data member in an object while spreading
   ```javascript
    console.log({...user, age: 20}); // OK to overwrite age
    console.log({age: 40, ...user}); // NG to overwrite age
   ``` 
* Refactoring and Organizing
  * Replace actions (i.e. store.dispatch( { JS_OBJ } ) ) with action generators to avoid typo
   ```javascript
    // action generators
    const increase = (payload = {}) => {
        return (
            {
                type: "INC",
                increaseBy: payload.increaseBy? payload.increaseBy: 1
            }
        );
    }
    // ...
    store.dispatch(increase({increaseBy: 100})); // 100
    store.dispatch(increase()); // 10
   ```
  * We can destructure the payload furthermore
   ```javascript
    const increase = ( {increaseBy = 1} = {}) => {
        return (
            {
                type: "INC",
                increaseBy: increaseBy
            }
        );
    }
   ```
* Reducers
  * Separate Reducer from Store
   ```javascript
    const Reducer = (state = {count: 0}, action) => {
        switch (action.type) {
            case "INC":
                return {
                    count: state.count + action.increaseBy
                };
            // ...
            default:
                return state;
        }
    }

    const store = createStore(Reducer);
   ```
  * Two principles
    * Reducers are pure functions
    * Never change states and actions directly
* Working with Multiple Reducers
  * Most of the time, there will be tons of states for an application. We need multiple Reducers to manage these states
  * For example, to develop an expensify app, we need the following states
   ```javascript
    const demoState = {
        expenses: [{
            id: 'ccc',
            desc: 'bbb',
            note: 'aaa',
            amount: 123,
            createdAt: 0
        }],
        filters: {
            text: 'rent',
            sortBy: 'amount',
            startDate: undefined,
            endDate: undefined
        }
    };
   ```
  * We will create two reducers, one for the expenses state, the other is for the filters states
    * ExpenseReducer
     ```javascript
      const ExpenseDefaultState = [];
      const expensesReducer = (state = ExpenseDefaultState, action) => {
          switch(action.type) {
              case ADD_EXPENSE:
              case REMOVE_EXPENSE:
              case EDIT_EXPENSE:
              default:
                  return state;
          }
      }
     ```
    * FilterReducer
     ```javascript
      const FilterDefaultState = {
          text: "rent",
          sortBy: "amount",
          startDate: undefined,
          endDate: undefined,
      };
      const filtersReducer = (state = FilterDefaultState, action) => {
          switch(action.type) {
              case SET_TEXT_FILTER:
              case SET_SORT_BY_DATE:
              case SET_SORT_BY_AMOUNT:
              case SET_START_DATE:
              case SET_END_DATE:
              default:
                  return state;
          }
      }
     ```
    * Combine these two reducers
      * Import
       ```javascript
        import {createStore, combineReducers} from 'redux';
       ```
      * Combine
       ```javascript
        const store = createStore(
            combineReducers(
                { 
                    expenses: expensesReducer,
                    filters: filtersReducer
                }
        ));
       ```
* Implement the Actions & Reducers
  * Add an expense
    * Install UUID
     ```sh
      npm install uuid@3.1.0
     ```
    * Action Implementation
     ```javascript
      const addExpense = ({desc = '', note = '', amount = 0, createdAt = 0} = {}) => {
          return {
              type: "ADD_EXPENSE",
              expense: {
                  id: uuid(),
                  desc: desc,
                  note: note,
                  amount: amount,
                  createdAt: createdAt
              }
          };
      };
     ```
    * Reducer Implementation
     ```javascript
      case 'ADD_EXPENSE':
        // The push() adds elements to the end of an array and returns the new length of the array. 
        // The concat() is used to merge arrays. 
           
        // Concat does not change the existing arrays, but instead returns a new array.
        // return state.concat(action.expense);
        return [...state, action.expense];
     ```
    * Caller
     ```javascript
      const item1 = store.dispatch(addExpense({desc: "Rent", amount: 100}));
     ```
  * Remove an expense
    * Implement Actions
     ```javascript
      const removeExpense = ({id = undefined} = {}) => {
          if (id) {
              return {
                  type: "REMOVE_EXPENSE",
                  id: id
              };
          }
      };
     ```
    * Implement Reducers
     ```javascript
      case 'REMOVE_EXPENSE':
          return state.filter((item) => {
              return item.id != action.id;
          });
     ```
    * Caller
     ```javascript
      store.dispatch(removeExpense({id: item1.expense.id}));
     ```
  * Edit an expense
    * Implement Actions
     ```javascript
      const editExpense = (id, updated) => {
        if (id) {
          return {
            type: "EDIT_EXPENSE",
            id: id,
            updated: updated      
          }
        }
      };
     ```
    * Implement Reducers
     ```javascript
      case 'EDIT_EXPENSE':
         return state.map((item) => {
             if (item.id === action.id) {
                 // leverage ES6 object spreading
                 return {...item, ...action.updated};
             } else {
                 return item;
             }
        })
     ```
    * Caller
     ```javascript
      store.dispatch(editExpense(item2.expense.id, {amount: 150000}));
     ```
* Wrap up Our Reducers
  * Filter related Actions
   ```javascript
    const setTextFilter = (text = '') => {
        return {
            type: "SET_TEXT_FILTER",
            text: text 
        };
    };
    const setSortByDate = () => {
        return {
            type: "SET_SORT_BY_DATE",
            sortBy: 'date'
        };
    };
    const setSortByAmount = () => {
        return {
            type: "SET_SORT_BY_AMOUNT",
            sortBy: 'amount'
        };
    };
    const setStartDate = (date = 0) => {
        return {
            type: "SET_START_DATE",
            startDate: date
        };
    };
    const setEndDate = (date = 0) => {
        return {
            type: "SET_END_DATE",
            endDate: date
        };
    };
   ```
  * Filter related Reducers
   ```javascript
    const filtersReducer = (state = FilterDefaultState, action) => {
        switch(action.type) {
            case 'SET_TEXT_FILTER':
                return {...state, text: action.text};
            case 'SET_SORT_BY_DATE':
            case 'SET_SORT_BY_AMOUNT':
                return {...state, sortBy: action.sortBy };
            case 'SET_START_DATE':
                return {...state, startDate: action.startDate};
            case 'SET_END_DATE':
                return {...state, endDate: action.endDate};
            default:
                return state;
        }
    }
   ```
  * Filter related callers
   ```javascript
    store.dispatch(setTextFilter('Coffee'));
    store.dispatch(setSortByDate());
    store.dispatch(setSortByAmount());
    store.dispatch(setStartDate(111));
    store.dispatch(setEndDate(222));
   ``` 
* Filtering Redux Data
  * Goal is to combine two types of state: expenses and filters
  * We can design a function to filter the expense data
    * Filter function
     ```javascript
      const filterData = (expenses, filters) => {
            return expenses.filter((expense) => {
                const textMatched = expense.desc.toLowerCase().includes(filters.text.toLowerCase());
        
                const startDateMatched = typeof filters.startDate !== 'number' ||
                    typeof expense.createdAt !== 'number' || 
                    expense.createdAt >= filters.startDate;
        
                const endDateMatched = typeof filters.endDate !== 'number' ||
                    typeof expense.createdAt !== 'number' || 
                    expense.createdAt <= filters.endDate;
        
                return textMatched && startDateMatched && endDateMatched;
            });
      }
     ```
    * Caller
     ```javascript
      const unsubsribe = store.subscribe(() => {
          const states = store.getState();
          const filteredExpenses = filterData(states.expenses, states.filters);
          console.log(filteredExpenses);
      });
     ```
    * State setup
     ```javascript
      const item1 = store.dispatch(addExpense({desc: "Rent", amount: 100, createdAt: 150}));
      const item2 = store.dispatch(addExpense({desc: "Coffee", amount: 50, createdAt: 250}));
      const item3 = store.dispatch(addExpense({desc: "Food", amount: 250, createdAt: 350}));

      store.dispatch(removeExpense({id: item3.expense.id}));
      store.dispatch(editExpense(item2.expense.id, {amount: 150}));

      store.dispatch(setTextFilter('Coffee'));
      store.dispatch(setSortByDate());
      store.dispatch(setSortByAmount());
      store.dispatch(setStartDate(100));
      store.dispatch(setEndDate(200));
     ```
* Sorting Redux Data
  * Modify filtered data by using [ array ].sort( *arrow_function_as_comparing_rule* )
   ```javascript
    const filterData = (expenses, filters) => {
        return expenses.filter((expense) => {
            const textMatched = expense.desc.toLowerCase().includes(filters.text.toLowerCase());
        
            const startDateMatched = typeof filters.startDate !== 'number' ||
                typeof expense.createdAt !== 'number' || 
                expense.createdAt >= filters.startDate;
        
            const endDateMatched = typeof filters.endDate !== 'number' ||
                typeof expense.createdAt !== 'number' || 
                expense.createdAt <= filters.endDate;
        
            return textMatched && startDateMatched && endDateMatched;
        }).sort((a, b) => {
            if (filters.sortBy === 'date') {
                // -1 goes to front, 1 goes to rear
                return a.createdAt < b.createdAt? 1 : -1;
            } else {
                return a.amount < b.amount? 1 : -1;
            }
        });
    }
   ```