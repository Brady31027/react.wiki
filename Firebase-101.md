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
            country: 'United States'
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
            country: 'United States'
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
  * Ref: https://firebase.google.com/docs/reference/js/firebase.database.Reference#set 
  * Example
   ```javascript
    root.set({
        name: 'Brady Cheng',
        age: 31,
        location: {
            city: 'Sunnyvale',
            country: 'United States'
        }
    }).then(() => {
        console.log('Data is saved successfully');
    }).catch(( error ) => {
        console.log('Something went wrong! ', error);
    });
   ```
* Remove Data from Firebase
  * Exactly the same as .set(null), or we can use remove()
  * Example
   ```javascript
    db.ref('body_spec/bmi').remove().then(() => {
        console.log('bmi data is removed successfully');
    }).catch((error) => {
        console.log('something went wrong!', error);
    })
   ```
* Update Date in Firebase
  * Similar to set() but subject to specific data member
  * Example
   ```javascript
    db.ref('body_spec').update({
        height: 182,
        weight: 78,
        fat: 0.20
    }).then(() => {
        console.log('body_spec is updated successfully');
    }).catch((error) => {
        console.log('something went wrong! ', error);
    })
   ```
  * An alternative syntax
   ```javascript
    db.ref().update({
        'body_spec/height': 183,
        'body_spec/weight': 77,
        'body_spec/fat': 0.15
    }).then(() => {
        console.log('body_spec is updated successfully');
    }).catch((error) => {
        console.log('something went wrong! ', error);
    })
   ```
* Fetch Data from Firebase 
  * One shot data fetching
    * Ref: https://firebase.google.com/docs/reference/js/firebase.database.Reference#once 
    * Example 
     ```javascript
      // read data from DB
      db.ref().once('value').then( (snapshot) => {
          const data = snapshot.val();
          console.log(data);
      }).catch((error)=> {
          console.log('something went wrong!', error)
      });
     ```
  * Continuously watching
    * Ref: https://firebase.google.com/docs/reference/js/firebase.database.Reference#on
    * Example  
     ```javascript
      // keep watching
      db.ref().on('value', (snapshot)=>{
          console.log(snapshot.val());
      });
     ```
   * We can add error handling code to on()
    ```javascript
     db.ref().on('value', (snapshot)=>{
        console.log(snapshot.val());
     }, (error) => {
        console.log(error);
     });
    ```
   * Stop subscribing
    ```javascript
     db.ref().off();
    ```
* Array Data in Firebase
  * Write array data to DB
    * Put data into an array (** NOT recommended** )
     ```javascript
      const people = [{
          name: 'AAA',
          gender: 'male',
          location: {
              city: 'Sunnyvale',
              country: 'US'
          }
      }, {
          name: 'BBB',
          gender: 'female',
          location: {
              city: 'Mountain View',
              country: 'US'
          }
      }];
      db.ref('people').set(people);
     ```
    * Put data into an object and use **ID** as the key ( **Recommended** )
     ```javascript
      const peopleForFirebase = {
          uuid001: {
              name: 'AAA',
              gender: 'male',
              location: {
                  city: 'Sunnyvale',
                  country: 'US'
              }
          },
          uuid002: {
              name: 'BBB',
              gender: 'female',
              location: {
                  city: 'Mountain View',
                  country: 'US'
              }
          }
      }
      db.ref('peopleForFirebase').set(peopleForFirebase);
     ```
    * If we set an array to DB, the default index will be a floating integer, i.e. 0, 1, 2,...etc.
    * If we set an object to DB, we can use our key value, i.e. uuid001 and uuid002 as the index.
    * Firebase can help us to generate such ID like this -- -LQpyPgsjjgxg6B8ZomR, if we use push() instead of set()
     ```javascript
      db.ref('peopleForFirebase').push({
          name: 'CCC',
              gender: 'male',
              location: {
                  city: 'Palo Alto',
                  country: 'US'
              }
      });
     ```
    * By using push(), new data will be appended to the existing parent node
  * Update date existing in DB
    * Fetch data according to the index such as -LQpyPgsjjgxg6B8ZomR
    * Update the obtained data via update()
    * Example
     ```javascript
      db.ref('peopleForFirebase/-LQpyPgsjjgxg6B8ZomR').update({ name: 'DDD'}).then(()=>{
          console.log('data is updated!');
      }).catch((e) => {
          console.log('something went wrong', e);
      });
     ```
  * Remove data from DB
    * Example
     ```javascript
      db.ref('peopleForFirebase/-LQpyPgsjjgxg6B8ZomR').remove();
     ```
  * Traverse the array data
   ```javascript
    db.ref('expenses').once('value').then((snapshot)=>{
        const data = [];
        snapshot.forEach((item) => {
            data.push({
                id: snapshot.key,
                ...item.val()}
            );
        });
        console.log(data);
    }).catch((e)=>{
        console.log('something went wrong while traversing data')
    });
   ```
  * Keep monitoring if the array data is changed
   ```javascript
    db.ref('expenses').on('value', (snapshot) => {
        const data = [];
        snapshot.forEach((item)=>{
            data.push(item.val());
        });
        console.log(data);
    }, (e) => {
        // if we fallback here, subscription will end automatically
        console.log('something went wrong');
    });
   ```
  * Special events
    * Use **child_removed** to see if there is any data being removed
     ```javascript
      db.ref('expenses').on('child_removed', (snapshot)=>{
          console.log(snapshot.key, snapshot.val());
      });
     ```
    * Use **child_changed** to see if there is any data being changed
     ```javascript
      db.ref('expenses').on('child_changed', (snapshot)=>{
          console.log(snapshot.key, snapshot.val());
      });
     ```
    * Use **child_added** to see if there is any new data coming (also on existing data)
     ```javascript
      db.ref('expenses').on('child_added', (snapshot)=>{
          console.log(snapshot.key, snapshot.val());
      });
     ```