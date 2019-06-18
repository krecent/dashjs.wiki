## Creating requests
You can initiate an AJAX request easily by using the `Dash.request` method  
**Syntax**
```js
Dash.request(url, data, success, method[, viewRequest]);
```

**Parameters**  
`url: string`
* URL to send request to  

`data: mixed`  
* A body of data to be sent in the XHR request, preferably FormData  

`success: Function`
* A callback function to run after AJAX return  

`method: string`
* The HTTP request method to use, such as "GET", "POST", "PUT", "DELETE", etc. Ignored for non-HTTP(S) URLs  

`viewRequest: Boolean`
* Is the request supposed to fetch a view/html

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
## Shortcut methods
You can use shortcut methods to create `get` and `post` requests.  
**.get() syntax**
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
