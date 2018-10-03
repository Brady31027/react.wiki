### Hello React
Goal
* Build a todo list app
* https://github.com/Brady31027/react/tree/master/react-js/to-do-list/src 

***
Agenda

* Setting up a web server
  * Create a simple HTML page
    * note 1: filename is index.html
    * note 2: file path is app_root/public/index.html
  ```html
    <!DOCTYPE html>
    <html>
      <head>
        <meta charset="UTF-8">
        <title> Section 2 </title>
      </head>
      <body>
         This is Section 2
      </body>
    </html>
  ```
  * Install live-server
  ```sh
    yarn global add live-server
  ```
  * Run HTML code via live-server
    * cd to app root
    * launch live-server
    ```sh
      live-server public/
    ```
* Hello React
  * Use CDN to link to React
  ```html
     <!-- use CDN -->
     <script src="https://unpkg.com/react@16.0.0/umd/react.development.js"></script>
     <script src="https://unpkg.com/react-dom@16.0.0/umd/react-dom.development.js"></script>
     <!-- local JS -->
     <script src="/scripts/app.js"></script>
  ```
  * Create JSX template for rendering
  ```html
   var template = <p>This is JSX expression</p>;
  ```
  * Bind JSX to a specific element such as div in HTML
  ```html
   <!-- in index.html -->
   <div id="app_root"></div>
  ```
  ```javascript
   // in app.js
   ReactDOM.render(template, document.getElementById('app_root'));
  ```
  * Since the browser can't recognize JSX, we will encounter Syntax error 
    * Use Babel to do the JSX translation
    * Otherwise we have to use the old fashion way -- React.createElement(...)
   
* Setting up Babel
* Exploring JSX
* JSX Expression
* Conditional Rendering in JSX
* ES6: const and let
* ES6: Arrow Functions
* Events and Attributes
* Data Binding
* Forms and Inputs
* Arrays in JSX
* Picking an option
* Visibility toggle
