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
  * Create some components to test routing function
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
    * BrowserRoute expects one root as its child, so we have to use div to wrap all the routing rules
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
  * Tell Webpack that we will handle the URL by ourselves -- modify webpack.config.js -- **historyApiFallback**
   ```javascript
    devServer: {
        contentBase:  path.join(__dirname, 'public'),
        historyApiFallback: true
    }
   ```
* Setting up a 404
  * Import -- import Switch from react-route-dom
   ```javascript
    import {BrowserRouter, Route, Switch} from 'react-router-dom';
   ```
  * Define 404 page
   ```javascript
    const NotFoundPage = () => (
        <div>
            404! Page not found!
        </div>
    );
   ```
  * Modify routing rules (replace div with **Switch**)
   ```javascript
    const routes = (
        <BrowserRouter>
            <Switch>
                <Route path='/' component={HomePage} exact={true}/>
                <Route path='/create' component={CreatePage}/>
                <Route path='/edit' component={EditPage}/>
                <Route path='/help' component={HelpPage}/>
                <Route component={NotFoundPage}/>
            </Switch>
        </BrowserRouter>
    );
   ```
* Linking Between Routes
  * How do we switch pages by events such as clicking a tab or a button?
    * Server-side routing -- by using anchor tag. i.e. href ...
    * Client-side routing -- by using Link tag in react-router-dom
  * Example
   ```javascript
    const NotFoundPage = () => (
        <div>
            404! Page not found!
            <br />
            <a href="/">Go Home by server-side rendering</a>
            <br />
            {
                // note: import {Link} from 'react-router-dom';
            }
            <Link to="/">Go Home by client-side rendering</Link>
        </div>
    );
   ```
  * Wrapping up the code
   ```javascript
    const Header = () => (
        <div>
            <h1> This is Header</h1>
            <Link to="/">Home</Link>
            <Link to="/create">Create</Link>
            <Link to="/edit">Edit</Link>
            <Link to="/help">Help</Link>
        </div>
    );

    const Footer = () => (
        <div>
            <h1>This is Footer</h1>
        </div>
    );

    const routes = (
        <BrowserRouter>
            <div>
                <Header />
                <Switch>
                    <Route path='/' component={HomePage} exact={true}/>
                    <Route path='/create' component={CreatePage}/>
                    <Route path='/edit' component={EditPage}/>
                    <Route path='/help' component={HelpPage}/>
                    <Route component={NotFoundPage}/>
                </Switch>
                <Footer />
            </div>
        </BrowserRouter>
    );
   ```
  * NavLink vs. Link
    * NavLink is basically the same as Link, but it supports more properties such as activeClassName
    * Reference: https://github.com/ReactTraining/react-router/blob/master/packages/react-router-dom/docs/api/NavLink.md
    * Quickly setup a SCSS environment for testing
      * Install
       ```sh
        npm install node-sass@4.9.4
        npm install css-loader@0.28.4
        npm install sass-loader@6.0.6
        npm install style-loader@0.18.2
       ```
      * Modify webpack.config.js to support css and scss
       ```javascript
        {
            test: /\.s?css$/,
            use: [
                'style-loader',
                'css-loader',
                'sass-loader'
            ]
        }
       ```
      * Create ./styles/_base.scss
       ```css
        .tab-selected {
            font-weight: bold;
        }
       ```
      * Import _base.scss
       ```javascript
        import './styles/_base.scss';
       ```
    * Refine routing code via NavLink
     ```javascript
      const Header = () => (
          <div>
              <h1> This is Header</h1>
              <NavLink to="/" activeClassName="tab-selected" exact={true}>Home</NavLink>
              <NavLink to="/create" activeClassName="tab-selected">Create</NavLink>
              <NavLink to="/edit" activeClassName="tab-selected">Edit</NavLink>
              <NavLink to="/help" activeClassName="tab-selected">Help</NavLink>
          </div>
      );
     ```
* Organizing Our Routes
  * First is to move router out from app.js to routes/AppRouter.js
  * Export AppRouter component
   ```javascript
    const AppRouter = () => (
        <BrowserRouter>
            <div>
                <Header />
                <Switch>
                    <Route path='/' component={HomePage} exact={true}/>
                    <Route path='/create' component={CreatePage}/>
                    <Route path='/edit' component={EditPage}/>
                    <Route path='/help' component={HelpPage}/>
                    <Route component={NotFoundPage}/>
                </Switch>
                <Footer />
            </div>
         </BrowserRouter>
     );
     export default AppRouter;
   ```
  * Move every page view to an isolated component
* Query Strings and URL Parameters
  * We can pass props between components even if the are connected via NavLink
  * How can we route between dynamic urls, for example, if we want to edit certain products, their urls be like...
    * /edit/123
    * /edit/456
    * /edit/789
  * Solution
    * Fix the location of the output bundle.js in index.html
     ```html
      <script src="/bundle.js"></script> <!--OK-->
      <script src="./bundle.js"></script> <!--NG-->
     ```
    * Edit dynamic routing rules
     ```javascript
      <Route path="/edit/:id" component={EditPage}/>
     ```
    * Implement EditPage component -- **props.match.params.id**
     ```javascript
      const EditPage = (props) => {
         return (
            <div>
                This is Edit Page : {props.match.params.id}
            </div>
         );
      };
     ```
* Router for Portfolio Site
  * Summarize the aforementioned techniques and build a portfolio site
    * Home Page
      * display the landing page
      * url: /
       ```javascript
        const HomePage = () => (
            <div>
                <p>This is Landing Page</p>
            </div>
        );
       ```
    * Portfolio Page
      * display a predefined items
      * url: /portfolio
       ```javascript
        const PortfolioPage = () => {
            const items = ['item1','item2', 'item3'];
            return (
                <div>
                    <p>This is Portfolio Page</p>
                    <ul>
                    {
                        items.map( (item) => {
                            const dst = `/portfolio/${item}`;
                            return (             
                                <li key={item}><Link to={dst}>{item}</Link></li>
                            ); 
                        })
                    }
                    </ul>
                </div>
            );
        };
       ```
    * Item Page
      * display a certain item
      * url: /portfolio/123
       ```javascript
        const ItemPage = (props) => {
            return (
                <div>
                    <p>This is Item Page : {props.match.params.id}</p>
                </div>
            );
        };
       ```
    * Contact Page
      * display the contact info
      * url: /contact
       ```javascript
        const ContactPage = () => (
            <div>
                <p>This is Contact Page</p>
            </div>
        );
       ```
    * 404 Page
      * display 404 page if the url doesn't match any rule
       ```javascript
        const NotFoundPage = () => (
            <div>
                <p>404! Page not found!</p>
                <br />
                <Link to="/">Go Home</Link>
            </div>
        );
       ```
    * Routing rules
     ```javascript
      const AppRouter = () => {
          return (
              <BrowserRouter>
                  <div>
                      <Header />
                      <Switch>
                          <Route path="/" component={HomePage} exact={true}/>
                          <Route path="/portfolio" component={PortfolioPage} exact={true}/>
                          <Route path="/portfolio/:id" component={ItemPage}/>
                          <Route path="/contact" component={ContactPage}/>
                          <Route component={NotFoundPage}/>
                      </Switch>
                  </div>
              </BrowserRouter>
          );
      };
     ```