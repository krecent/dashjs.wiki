## Binding events
Use the `.bind()` method of the `Dashboard.events` object if you are not using jQuery's `.on()`, without these methods, your events won't fire on elements within your **contents wrapper**. Bind events as shown below.
```js
Dashboard.events.bind(event, parentSelector, elementSelector, function(e) {
    this.classList.add('active');

    /**
     * The user has been authenticated.
     *
     * @param  string  event  Event to bind eg. 'click'
     * @param  string  parentSelector  Parent guaranteed present immediately after DOMContentLoaded eg. '#contents'
     * @param  string  elementSelector  Child element to bind the event to eg. '.modal-trigger'
    */
});
```
Note that you can access the event.currentTarget via the `this` reference.

## Via data-action HTML attribute
You can bind click events to elements easily with the **data-action** attribute. You just need to define a `data-action` html attribute on the elements you'd like to bind the event to, set it to a function to execute and then define the function in your script.

```html
<button id="click-me" data-action="openImageUploadBox"></button>
```
In your script define `openImageUploadBox` via the `Dashboard.actions` object

```js
Dashboard.actions.openImageUploadBox = function(e){
    // This function will be called when you click on button#click-me, that's it!
}
```

## Binding data
You can bind data stored in the DOM to other placeholders or even form elements easily with `Dashboard.bindMany`, to set up a relationship, use the HTML attribute `data-name` using the same value for corresponding placeholders.

**Syntax**  
```js
Dashboard.bindMany(bindFrom, placeholderElement);
```

**Parameters**  
`bindFrom`

***

# Utilities
## Displaying photos from file system
Sometimes you want users to preview a photo before setting as profile picture or as display picture for an item. You can display photos from the the users file system using Utilities.showPhoto(). You may only want to do this within an event (.onchange) handler.

```js
Utilities.showPhoto(input, preview)

// Example
Utility.showPhoto(e.target, document.getElementById('cover-img'));
```
**Parameters**
input = An <input type="file"/>
preview = An <img id="give-it-an-id"/>

Ocassionally, you may want to do something like initializing a cropper after the image has been loaded. 

```js
Utility.showPhoto.ready = function() {
    //Initialize cropper here
}
```
Don't forget to include a file input in your form.