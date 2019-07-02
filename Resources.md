## Creating Resources
The easiest way to create a resource is through the `Dash.submit()` method and `Dash.resource()` helper. Let's look at `Dash.submit()`.

**Syntax**
```js
Dash.submit(formId, callback(e, formdata, action) => {
    // Create a resource here
}, inputArr);
```

**Parameters**  
`formId`
* The id of the form to bind onsubmit event to

`callback`  
* Submit event callback

`formdata`
* A FormData object of all input elements with `name` attributes found in the form

`action`
* The value of the action attribute of the form element 

`inputArr: Array`  
* Array of the *names of required input fields  

The easiest way to initiate an AJAX request to create a resource on the server is via the `Dash.resource()` **helper**. Using the helper requires you to set a base URL for resources via `Dash.config.baseResourceURL` as shown below.
```js
Dash.init({
    baseResourceURL: 'https://site.com/api/v1',
});

// OR

Dash.config.baseResourceURL = 'https://site.com/api/v1';
``` 

**Syntax**
```js
Dash.resource(resource).create(formdata, callback[, config]);
```
**Paramters**  
`resource: string`
* The resource name eg. users  

`formdata: FormData`
* Form data to send as request payload  

`callback: Function`
* Callback function to execute after ajax call return  

`Object: config`  
* Configuation object containing options for making requests  

**Example**
```js
// Submit event listener
Dash.submit('open-issue-form', (e, formdata) => {
    // formdata automatically serialized by DashJS from form#open-issue-form
    Dash.resource('issues').create(formdata, function (response) {
        console.log(response);
    });
});
```

Also you can create a resource or initiate an AJAX request which creates a resource on the server, via `Dash.resources.create` method.  

**Syntax**
```js
Dash.resources.create(url, data, callback[, config]);
```
**Parameters**  
`url: string`  
* The resource url to send request to

`data: FormData`  
* The data to include in request payload should be FormData  

`callback: Function`  
* Callback to execute on request success  

`Object: config`  
* Configuation object containing options for making requests  

`response: mixed`  
The response of the ajax request  

**Example**
```js
Dash.resources.create(null, function(response){
    // Do something with the response 
    Dash.notify(response.message);
});
```
DashJS will look for the active form, serialize all **input**, **select** and **textarea** elements with a `name` attribute and initiate a POST AJAX request to the `action` of the active form or the **url** passed as the first argument to `Dash.resources.create`.

## Deleting Resources
DashJS provides a simple API for initiating resource deleting requests via the `Dash.resource` **helper**. DashJS will open an ajax request with method DELETE for resource deletes.  

**Syntax**
```js    
Dash.resource(resourceName).delete(id[, callback][, data][, config]);
```

**Parameters**  
`resourceName`
* The resource name eg. users  

`id`  
* ID of the resource eg. 5  

`callback`  
* Function to call after ajax request return  

`data`  
* Data to add to request payload  

`action`
* The value of the action attribute of the form element 

**Example**  
```js
Dash.resource('members').delete(2, function(response){
    console.log(response);
    // Request returned
});
```
## Updating Resources
The easiest method is to use `Dash.resource()` helper.