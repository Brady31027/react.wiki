* Prerequisites
  * DOM v.s. Virtual DOM
  * Babel
    * Translate ReactJS to Vanilla JS
    * Install Babel
      * $npm init under proj folder
      * $npm install --save-dev babel-cli babel-preset-react
    * Setup Babel Env
      * Create .babelrc file in the root of the proj
        * Add { "presets" : [react] }
      * Modify package.json
        * "script":{ "babel" : "babel app --watch -d build" }
    * Execute Bable CLI
        * $npm run babel
  * JSX
