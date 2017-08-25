## Fetching views

To fetch views add class 'view-btn' to your view buttons. in order for dashboard.js to fetch the right views, add a data-href attribute to the button eg.

You can also use any class or selector and set the Global option for view buttons

```js
Global.viewBtn = 'selector';
```

You need to tell dashboard.js which wrapper element in your html should contain your fetched views.
```css
div#content
```

Note that this wrapper's content will be totally replaced with fetched views, by default dashboard.js will attempt to set the view wrapper to div#content, however you can set it to anything.
eg.

```js
Global.content = 'selector';
```

# Extending get view
Make sure you know what you're doing before you use this feature else you will overide the normal behavior of .getView()
In the process of fetching and showing views, you might want to do something else like show a message or a progress bar. To do that just extend the .getView() method of the Dashboard object.

```js
Dashboard.getView.extend = function(xhr) {
	//You can access the xhr object here
	//Bind events to xhr here
}
```

Note that if you define a .onreadystatechange handler in Dashboard.getView.extend() closure, you would have to call 

```js
Dashboard.viewReadyStateChange(xhr);

```
in your callback, else you will overide the default behavior of Dashboard.getView() and your views will not show.
If you simply want to execute some callback or function after dashboard.js is done fetching views, set

```js
Global.afterView = function() {
    //Initialize an input element or something else
};
```

# Manually fetching views

You can manually fetch views if you know the view url, you might want to only do this in an event handler.

```js
Dashboard.getView('http://site.com/dashboard/views/books');

```

# Reloading views manually

You can reload your views manually by calling,

```js
Dashboard.reload();
// Note this does'nt reload the whole window, just the content wrapper.
```

## Events
# Binding Events to elements

You are strongly adviced to use the .bind() method if you are not using jQuery's .on() event delegation method, this is because you want all dynamic elements to fire your events (without the above methods, they won't fire anything), and you want to prevent binding listners to 100s of elements at once.

The .bind() method can be accessed via the Events object. eg

```js
Events.bind('click', '.side-nav', '.nav-item.view-btn', function(e) {
    $(this).addClass('active').siblings().removeClass('active');

    // click is any event
    // .side-nav  The parent node, the event is bound to this element but can't trigger 
    // .nav-item.view-btn  The child element that should actually fire the event
    // funtion(e){}  The callback
});
/**
* Syntax
* 
* Events.bind(event, parentSelector, selector, function);
*/
```

Note that you access the currentTarget via 'this' reference.

# Via data-action HTML attribute

This method is simpler in that you only need to set a data-action attribute on your button or link, pass a function to execute and then define the function in your script.

```html
<button id="click-me" data-action="openImageUploadBox"></button>

```
In your script you define openImageUploadBox via dashboard.js's Actions object

```js
Actions.openImageUploadBox = function(e){
	// This will run when you click on #click-me, that's it
}
```

Note you can't use the following as function names delete, update, create. Be specific.

# Handlers

If you want to tidy up things a little bit, use the Handlers object.

```js
Handlers.openImageUpload = function(e){
	// some callback here
}

Actions.openImageUploadBox = Handlers.openImageUpload;
```
You can use the Handlers object for any other events related purposes in your own app.


## Actions
# Create
To create a resource or initiate a create resource AJAX request, you can call the .create() method

```js
Actions.saveCollection = function(e){
	Action.create(url);
	// Note url is optional
}
```
This works gracefully if your form is wrapped within a '.modal.active'
Alternately, (Why are you not using '.modal.active') set active modals/containers.

```js
Global.activeModal = <selector>

```
Note that there can be only one active modal at a time. Always make sure your modals

## Utilities
# Displaying photos from file system
Sometimes you want users to preview a photo before setting as profile picture or as display picture for an item. You can display photos from the the users file system using Utilities.showPhoto(). You may only want to do this within an event (.onchange) handler.

```js
Utilities.showPhoto(input, preview)

//Example
Utility.showPhoto(e.target, document.getElementById('cover-img'));

```
#Parameters
input = An <input type="file"/>
preview = An <img id="give-it-an-id"/>

Ocassionally, you may want to do something like initializing a cropper after the image has been loaded. 

```js
Utility.showPhoto.ready = function() {
    //Initialize cropper here
}
```
#Note
Don't forget to include your file input in your form.