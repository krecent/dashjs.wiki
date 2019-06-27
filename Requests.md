## Creating requests
You can initiate an AJAX request easily by using the `Dash.request()` method  
**Syntax**
```js
Dash.request(url, data, success [, configuration]);
```

**Parameters**  
`url: string`
* URL to send request to  

`data: mixed`  
* A body of data to be sent in the XHR request, preferably FormData  

`success: Function`
* A callback function to run after AJAX return   

`configuration: Object`
* Configuation object containing options for making requests. These are the available options when configuring requests.
```js
{
    // {String} The HTTP request method to use, such as "GET", "POST", "PUT", "DELETE", etc.
    method: 'GET',
    // {Boolean} Is the request fetching a view/html
    isViewRequest: false,
    // {Object} Headers to add to request
    headers: {},
    // {Function} Callback to handle errors
    error: null,
}
```

**Example**
```js
var data = {
    username: 'johndoe'
    firstname: 'John',
    lastname: 'Doe',
};

var success = function(response){
    console.log(response)
};

Dash.request('https://app.com/api/v1/users', data, success, 'GET');

```
### Shortcut methods
You can use shortcut methods to create `get` and `post` requests.  
**.get()**
```js
Dash.get(url, data, success);
```
**Parameters**  
`url: string`
* URL to send request to  

`data: mixed`  
* A body of data to be sent in the XHR request, preferably FormData  

`success: Function`
* A callback function to run after AJAX return   
