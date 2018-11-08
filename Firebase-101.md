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
* Primises with Firebase
* Remove Data from Firebase
* Update Date in Firebase
* Fetch Data from Firebase
* Array Data in Firebase