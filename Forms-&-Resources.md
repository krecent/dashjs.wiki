## Creating Resources
The easiest way to create a resource is through the `Dashboard.submit` and `Dashboard.resources.create` functions. Let's look at `Dashboard.submit`.

**Syntax**
```js
D.submit(formId, callback(e, formdata, action) => {
    // Create a resource here
}, [inputArr]);
```

**Parameters**

`formId`
  
  The id of the form to bind onsubmit event to

`callback`

  Submit event callback

`formdata`

  A FormData object of all input elements found in the form

***

To create a resource or initiate an AJAX request which creates a resource on the server, you need to call the `Dashboard.resources.create()` method. To use this feature define the selector for your active forms via `Dashboard.config.activeForm` config

```js
Dashboard.config.activeForm = '.modal.open form';
```
**Syntax**
```js
Dashboard.resources.create(uri, data, function callback([response]){
    // Do something with the response 
    Dashboard.notify(response.message);
});
```
**Parameters**

`uri`  
* The resource uri/url to send request to

`data`  
* The data to include in request payload should be FormData

`callback`  
* Callback to execute on request success  
`response`  
The response of the ajax request

```js
Dashboard.resources.create(null, function(response){
    // Do something with the response 
    Dashboard.notify(response.message);
});
```
DashboardJS will look for the active form, serialize all **input**, **select** and **textarea** elements with a `name` attribute and initiate a POST AJAX request to the `action` of the active form or the **url** passed as the first argument to `Dashboard.resources.create()`.

Now combined, you can 
```js
D.submit('create-user-form', (e, formdata, action) => {
    // Create a resource, 
    D.resources.create(action, formdata, function (response) {
        // do something with response
    });
}, ['username']);
```

## Active Form  
You can get the currently active form if you've already defined the class for active forms via `Dashboard.config.activeForm`
```js
Dashboard.getActiveForm();
```