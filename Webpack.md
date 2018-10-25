Agenda

* What is Webpack
  * As module organizer
  * As module bundler
  * Example:
    * We have tones of files such as index.html, app.js, util.js, react.js, and react-dom.js
    * By using webpack, we can organize them as follows
      * public/
        * index.html
      * src/
        * app.js
        * util.js
      * node_modules/
        * react.js
        * react-dom.js
    * Webpack can further bundle these source files and generate a bundle.js in public folder
    * What does the index.html need is to import the generated bundle.js 
* Avoid Global Modules
  * Why
    * We can't track installed modules in package.json 
    * Not easy to do automation because we have to control the flow with machine-dependent OPs and commands
  * How
    * Remove babel-cli global module
      * npm uninstall -g babel-cli (windows)
      * yarn global remove babel-cli (Mac)
    * Remove live-server global module
      * npm uninstall -g live-server (windows)
      * yarn global remove live-server (Mac)
    * Add babel-cli local module
      * npm install babel-cli@6.24.1 (Windows)
      * yarn add babel-cli@6.24.1 (Mac)
    * Add live-server local module
      * npm install live-server (Windows)
      * yarn add live-server (Mac)
  * Use script to do the automation
    * How to setup babel as alias command -- use **scripts** tag in package.json
    ```json
     "scripts": {
       "build": "babel src/app.js --out-file=public/scripts/app.js --presets=env,react --watch"
       # "build": "babel src\\app.js --out-file=public\\scripts\\app.js --presets=env,react --watch" (windows)
     },
    ```
    * How to trigger babel commands
    ```sh
      yarn run build
    ```
    * Trouble shooting on **Windows**
      * Sometimes dependencies will be broken, so developers must install babel presets again
      ```sh
       npm install babel-preset-env@1.5.2
       npm install babel-preset-react@6.24.1
      ```
    * How to setup live-server as alias command -- use **scripts** tag in package.json
    ```json
     "scripts": {
       "serve": "live-server public/"
     },
    ```
    * How to trigger live-server commands
    ```sh
     yarn run serve
    ```
* Install & Config Webpack
  * Install webpack
    * on Mac
    ```sh
     yarn add webpack@3.1.0
    ```
    * on Windows
    ```sh
     npm install webpack@3.1.0
    ```
  * Setup scripts in packages.json
    * before webpack (use Windows as an example)
    ```json
     "scripts": {
       "serve": "live-server public/",
       # if running on Mac, change \\ to /
       "build": "babel src\\app.js --out-file=public\\scripts\\app.js --presets=env,react --watch"
     },
    ```
    * after webpack
      * Install babel-loader for webpack
      ```sh
       npm install babel-loader@7.1.1  (we can use yarn add ... on Mac as well)
      ```
      * Install babel-core for webpack
      ```sh
       npm install babel-core@6.25.0
      ```
      * Install react and react-dom locally
      ```sh
       npm install react@15.6.1
       npm install react-dom@15.6.1
      ```
      * Create webpack.config.js (same level as package.json)
      ```javascript
       const path = require('path');

       module.exports = {
           entry: './src/app.js',
           output: {
               path: path.join(__dirname, 'public'),
               filename: 'bundle.js'
           },
           module: {
               rules: [
                   {
                       loader: 'babel-loader',
                       test: /\.js$/,
                       exclude: /node_modules/
                   }
               ]
           }
       }
      ```
      * Modify package.json
      ```json
       "scripts": {
         "serve": "live-server public/",
         "build": "webpack --watch",
         "build-babel": "babel src\\app.js --out-file=public\\scripts\\app.js --presets=env,react --watch"
       },
      ```
      * Create .babelrc in order to setup the presets
      ```json
       {
          "presets": ["env", "react"]
       }
      ```
      * Remove public/scripts/  (no need to use this folder because we have bundle.js)
      * Link bundle.js only in index.html
      ```html
       <body>
         This is Section 2
         <div id="app"></div>
         <script src="./bundle.js"></script>
       </body>
      ```
      * Link React and ReactDOM in app.js because we've removed all the CDN links
      ```javascript
       import React from 'react';
       import ReactDOM from 'react-dom';
      ```
* ES6 Import & Export
  * Simple example
    * util.js
    ```javascript
     console.log('util is running');
    ```
    * app.js
    ```javascript
     import './util.js';

     console.log('app is running');
    ```
    * Webpack build log
    ```sh
     Hash: e3a85827e3f77f81f69e
     Version: webpack 3.1.0
     Time: 52ms
     Asset     Size  Chunks             Chunk Names
     bundle.js  2.69 kB       0  [emitted]  main
     [0] ./src/app.js 68 bytes {0} [built]
     [1] ./src/util.js 46 bytes {0} [built]
    ```
    * output
    ```sh
     util is running
     app is running
    ```
  * Let's add a function in util.js and try to call it from app.js
    * Two types of exports -- default export and named export
      * named export
       ```javascript
        export { function_name };  // {} is a export reference, not a JS obj, so we can't use {AAA:BBB}
       ```
    * Every file can have multiple named exports but only one default export
    * util.js
    ```javascript
     console.log('util is running');
     const square = (x) => x * x;
     export {square};
    ```
    * app.js
    ```javascript
     // since we use named export in util.js, the import obj must have the same name
     import {square} from './util.js';
     console.log('app is running');
     console.log(square(10));
    ```
  * We can export multiple named objs
    * util.js
     ```javascript
      console.log('util is running');

      const square = (x) => x * x;
      const add = (x, y) => x + y;

      export {square, add};
     ```
    * app.js
     ```javascript
      import {square, add} from './util.js'; // order isn't matter

      console.log('app is running');
      console.log(square(10));
      console.log(add(3, 4));
     ```
  * in-line export
   ```javascript
    console.log('util is running');

    export const square = (x) => x * x;
    export const add = (x, y) => x + y;
   ```
* Default Export
  * We can only have **one** default export
  * Set to default via "as default" during export
   ```javascript
    console.log('util is running');

    const square = (x) => x * x;
    const add = (x, y) => x + y;
    const sub = (x, y) => x - y;

    export {square, add, sub as default};
   ```
  * import default export in front of named export, supports arbitrary naming 
   ```javascript
    import sub_default, {square, add} from './util.js';

    console.log('app is running');
    console.log(square(10));
    console.log(add(3, 4));
    console.log(sub_default(13, 4));
   ```
  * We can't do the regular inline default export unless we skip the declaration -> **no expression, only obj!**
   ```javascript
    console.log('util is running');

    export const square = (x) => x * x;
    export const add = (x, y) => x + y;
    // export default const sub = (x, y) => x - y; // NG!
    const sub = (x, y) => x - y; 
    export default sub; // OK!
   ```
   ```javascript
    console.log('util is running');

    export const square = (x) => x * x;
    export const add = (x, y) => x + y;

    export default (x, y) => x - y; // OK!
   ```
* Import NPM Modules
  * Use validator as an example
    * https://www.npmjs.com/package/validator 
  * Install
   ```sh
    npm install validator@8.0.0
   ```
  * Import validator
   ```javascript
    import validator from 'validator';
   ```
  * Use the imported module
   ```javascript
    import validator from 'validator';

    const valid = validator.isEmail('aaa@bb.cc');
    console.log(valid);
   ```
  * Use react and react-dom as examples -- like we did before
   ```sh
     npm install react@15.6.1
     npm install react-dom@15.6.1
   ```
* Setup Babel with Webpack
  * If we use Webpack to build our code, we MUST let Webpack know how to build them
    * E.g. How does Webpack know to use Babel to translate ES6 code to ES5 standard? -- module::rules
     ```sh
      npm install babel-core@6.25.0
      npm install babel-loader@7.1.1
     ```
     ```javascript
      module.exports = {
           entry: './src/app.js',
           output: {
               path: path.join(__dirname, 'public'),
               filename: 'bundle.js'
           },
           module: {
               rules: [
                   {
                       loader: 'babel-loader',
                       test: /\.js$/,
                       exclude: /node_modules/
                   }
               ]
           }
       }
     ```
    * How does Babel know which presets to use? -- .babelrc
     ```json
      {
         "presets": ["env", "react"]
      }
     ```
* One Component Per File
  * Separate each component, using Actions.js as an example
    * import react for each component
    * export this component
     ```javascript
      import React from 'react';

      const Actions = (props) => {
          return (
              <div>
                  <button onClick={props.inc}>increase</button>
                  <button onClick={props.dec} >decrease</button>
                  <button onClick={props.res}>reset</button>
              </div>
          );
      }

      export default Actions;
     ```
    * import each component in the root component
     ```javascript
      import Actions from './components/Actions';
     ```
* Source Map with Webpack
  * Since we've packed everything into a bundle.js file, it's hard for us to backtrace if there is a bug
  * Solution is to use source map -- modify **webpack.confing.js**
  ```json
   devtool: 'cheap-module-eval-source-map'
  ```
* Webpack Dev Server
  * There is nothing wrong with the live-server, but webpack-dev-server will be more convenient for us
  * Install webpack-dev-server
   ```sh
    npm install webpack-dev-server@2.5.1
   ```
  * Modify **webpack.config.js** to tell webpack where the public assets are
   ```javascript
    devServer: {
        contentBase:  path.join(__dirname, 'public')
    }
   ``` 
  * Modify **package.json**
    * Legacy setting
     ```json
      "scripts": {
          "serve": "live-server public/",
          "build": "webpack  --watch",
          "build-babel": "babel src\\app.js --out-file=public\\scripts\\app.js --presets=env,react --watch"
      },
     ```
    * New setting
     ```json
      "scripts": {
          "build": "webpack",
          "serve": "webpack-dev-server" 
      },
     ```
  * Advantages
    * We don't have to run two terminal consoles anymore
    * What we have to do now
     ```sh
      yarn run build
      yarn run serve
     ```
* ES6 Class Properties
  * Skip this section because it's only in stage2, not yet to be written in spec
    * https://babeljs.io/docs/en/babel-plugin-proposal-class-properties
