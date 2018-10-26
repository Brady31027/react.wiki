Agenda

* Server vs. Client Routing
  * Client side routing is not only fast but also helps to reduce server loading
    * Try to use client side routing as most as possiable
* React-Router 101
  * Install
   ```sh
    npm install react-router-dom@4.2.2
   ```
  * Import
   ```javascript
    import {BrowserRouter, Route} from 'react-router-dom';
   ```
  * Create some component for routing
   ```javascript
    const HomePage = () => (
        <div>
            This is Home Page
        </div>
    );

    const CreatePage = () => (
        <div>
            This is Create Page
        </div>
    );
   ```
  * Define our own routing rules
    * BrowserRoute expect one root as its child, so we have to use div to wrap all the routing rules
    * For each routing rule, pattern is like \<Route path=... component=... /\>
     ```javascript    
      const routes = (
          <BrowserRouter>
              <div>
                  <Route path='/' component={HomePage} exact={true}/>
                  <Route path='/create' component={CreatePage}/>
              </div>
          </BrowserRouter>
      );
     ```
    * We don't have any trigger point to change the url, so we manually change the url by ourself
     ```sh
      http://127.0.0.1:8080/create
     ```
    * To avoid the root path being re-matched, we set exact attribute to true
     ```javascript
      <Route path='/' component={HomePage} exact={true}/>
     ```
    * Webpack will treat the routing as server-side routing by default, so we will get the error
     ```sh
      Cannot GET /create
     ```
  * Enable Client side routing -- **historyApiFallback**
   ```javascript
    devServer: {
        contentBase:  path.join(__dirname, 'public'),
        historyApiFallback: true
    }
   ```
* Setting up a 404
* Linking Between Routes
* Organizing Our Routes
* Query Strings and URL Parameters
* Router for Portfolio Site