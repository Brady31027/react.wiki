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
      <script src="https://unpkg.com/react@16.0.0/umd/react.development.js"></script>
      <script src="https://unpkg.com/react-dom@16.0.0/umd/react-dom.development.js"></script>
      <script src="/scripts/app.js"></script>
  ```
  * Note: react & react-dom are from CDN; /scripts/app.js is under app root, i.e. public/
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
