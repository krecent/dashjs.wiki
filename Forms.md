## Active Form  
If you've configured the selector for active forms, you can query the current active form via `Dash.getActiveForm()`. 

**Example**
```js
const activeForm = Dash.getActiveForm();
```

## Submitting a Form
DashJS provides a simple API to handle form submission events. If a user clicks on a submit button within a form element DashJS automatically serializes all inputs with a `name` attributes and make them available in the `callback`. This is done via `Dash.submit()`

**Syntax**
```js
Dash.submit(formId, callback(e, formdata, action) => {
    // Initiate request here
}, inputArray);
```

**Parameters**  
`formId: string`
* The id of the form you're targeting  

`callback: Function`  
* Submit event callback

`formdata: FormData`
* A FormData object of all input elements with `name` attributes found in the form

`action: string`
* The value of the action attribute of the form element 

`inputArray: Array`  
* Array of the *names of required input fields  
