# Config & Initialization
```js
{
    // When set to true reloads the dashboard content after a successful return of `Dash.resources.create`
    // {boolean}
     autoReload:false,

    // CSS selector for the dashboard content wrapper
    // {string} 
    content:'#content',

    // CSS selector of active form i.e the general CSS selector of a form that is currently being edited
    // {string} 
    activeForm:null,

    // Base API endpoint e.g. https://your-app.com/api/v1
    // {string} 
    baseResourceURL:null,

    // Default headers to be passed with every request/API call
    // {object} 
    requestHeaders:{},

    // This when set to true will trigger a click on the first item in your view anchor...
    // NodeList i.e. the first link in your app menu
    // {boolean} 
    triggerInitialViewFetch:false,

    // General CSS selector for your view anchors / app menu
    // {string} 
    viewSelector:'.view-anchor',

    // CSS selector for reload button i.e. button to reload your dashboard/app content...
    // only leaving menu and other static components intact.
    // {string} 
    reloadSelector:'.reload',

    // Temporarily turns off automatic dashboard reload after a successful resource ajax request
    // sets to false after request.
    // {boolean} 
    tempOffAutoReload:false,
}
```
***

To configure your application, initialize DashJS passing configuration options as an object
```js
Dash.init({
    autoReload : true,
    content : '.view-item'
});
```
Note that you do not need to pass any options to `Dash.init()` if you're fine with the defaults. Just initialize before any DashJS specific code as shown below.
```js
Dash.init();
```