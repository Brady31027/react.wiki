Agenda

* Getting Firebase
  * Go to firebase.google.com to create a new project
    * Once the project is created, we will see a function menu on the left hand side
    * We will be focus on Authentication and Database parts
      * Database: use "**runtime database**" instead of "cloud firestone beta"
      * Modify database rules for development
       ```javascript
        {
          "rules": {
             ".read": true,
             ".write": true
          }
        }
       ```
    * Go back to **Project Overview**
      * Select Web-based integration and fetch project config info
       ```javascript
        <script src="https://www.gstatic.com/firebasejs/5.5.7/firebase.js"></script>
        <script>
            // Initialize Firebase
            var config = {
                apiKey: "xxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxx",
                authDomain: "xxxxxxx-xxxxx.firebaseapp.com",
                databaseURL: "https://xxxxxxxxxx-xxxxx.firebaseio.com",
                projectId: "xxxxxxxxxx-xxxxx",
                storageBucket: "xxxxxxxxxx-xxxxx.appspot.com",
                messagingSenderId: "xxxxxxxxxx"
            };
            firebase.initializeApp(config);
        </script>
       ```
    * Install
     ```sh
      npm install firebase@4.2.0
     ```
    * Create src/firebase/firebase.js
    * Import
     ```javascript
      // import all named exports and dump them as firebase,
      // we can use these named exports via firebase.xxx
      import * as firebase from 'firebase';
     ```
    * Connect to Firebase
     ```javascript
      const config = {
          apiKey: "xxxxxxxx",
          authDomain: "xxxxxxx.firebaseapp.com",
          databaseURL: "https://xxxxxxxx.firebaseio.com",
          projectId: "xxxxxxxx",
          storageBucket: "xxxxxxxxxxx.appspot.com",
          messagingSenderId: "xxxxxxxxxx"
      };
      firebase.initializeApp(config);
     ```
* Write Data to Firebase
  * Write a simple data to Firebase
   ```javascript
    // get DB root
    const root = firebase.database().ref();

    // write a JS obj to DB
    root.set({
        name: 'Brady Cheng',
        age: 31,
        location: {
            city: 'Sunnyvale',
            contry: 'United States'
        }
    });
   ```
  * Presumably we will use root.set() once because it will overwrite the database
   ```javascript
    root.set('This is one');
    root.set('This is two'); // overwrite 'This is one'
   ```
  * Update data member in the existing data
   ```javascript
    // get DB
    const db = firebase.database();
    // get DB root
    const root = firebase.database().ref();
    
    // write a JS obj to DB
    root.set({
        name: 'Brady Cheng',
        age: 31,
        location: {
            city: 'Sunnyvale',
            contry: 'United States'
        }
    });
    
    // update existing data member
    db.ref('age').set(30);
    db.ref('location/city').set('San Jose');

    // add data member to the same root
    db.ref('body_spec').set({
        height: 180,
        weight: 75
    });
   ```
* ES6 Promises
  * Promise can help us to execute heavy tasks with async way
  * Basic usage
    * New a Promise object with an arrow function which contains two callbacks
      * Resolve: task is done successfully
      * Reject: something went wrong during task execution
    * Call promise_obj.then() to handle the return data from Resolve or Reject
      * If data is from Resolve, we can obtain the return obj in the **then** block
      * If data is from Reject, we can obtain the return ob in the **catch** block
    * Example
     ```javascript
      const promise = new Promise((resolve, reject) => {
           setTimeout(() => {
             resolve("Task is done successfully");
           }, 1000); // trigger in 1 sec

          // We can only have one resolve() or reject() because it behaves like "return",
          // so the following code won't be executed
          setTimeout(() => {
             reject("Something went wrong");
          }, 3000); // trigger in 3 sec
      });

      promise.then((data)=> {
         console.log(data);
      }).catch((error) => {
         console.log(error);
      });
     ```  
    * then().catch() can be simplified as the following code
     ```javascript
      promise.then((data)=> {
         console.log(data);
      }, (error) => {
         console.log(error);
      });
     ```
* Primises with Firebase
* Remove Data from Firebase
* Update Date in Firebase
* Fetch Data from Firebase
* Array Data in Firebase