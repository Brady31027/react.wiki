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
* Default Export
* Import NPM Modules
* Setup Babel with Webpack
* One Component Per File
* Source Map with Webpack
* Webpack Dev Server
* ES6 Class Properties
