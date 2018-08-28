# Initialization
After setting your configuration you need to boot DashboardJS by initializing as below
```js
Dashboard.init();
```

# Views
## Fetching views
To fetch views from the server and add it to your dashboard, add class `view-anchor` to your view buttons/anchors via the `class` attribute. DashboardJS can only fetch the right views to get if it knows where to get them, add a `data-href` attribute to the buttons or anchors (_any other element will work_) setting them to the absolute path to the views eg.
```html
<li class="view-anchor" data-href="/view/books">Books</li>
<li class="view-anchor" data-href="/view/users">Users</li>
```
You can also use any class other than `view-anchor` or any selector to define your view anchors. To do this set the config option for view anchors in your script.

```js
Dashboard.config.viewSelector = '.side-panel ul.nav li';
```
## Content
You need to tell dashboard.js which wrapper element in your html should contain your fetched views. Preferably, use a div with id attribute being 'content'.
```css
div#content
```
Note that this wrapper's content will be completely replaced with the contents of fetched views, by default dashboard.js will attempt to set the view wrapper to div#content, however you can set it to anything in your js.
eg.
```js
Dashboard.config.content = '#content';
```
Note that, you have to set the width and height of your 'content wrapper' to an appropriate size.

## Extending Dashboard.getView()
Care must be taken while using this feature else you will overide the normal behavior of .getView().
In the process of fetching and showing views, you might want to do something else like show a message or a progress bar. To do that, just extend the .getView() method of the Dashboard object.

```js
Dashboard.getView.extend = function(xhr) {
    //You can access the xhr object here
    //and you can bind events to xhr here
}
```
Note that if you define a `.onreadystatechange` handler within the Dashboard.getView.extend(), you would have to manually call
```js
Dashboard.viewReadyStateChange(xhr);
```
after your definition within your closure else you will overide the default behavior of Dashboard.getView() and your views will not show. 
If you simply want to execute some callback after DashboardJS is done fetching views, do so using `Dashboard.getView.then` property of `Dashboard.getView`.
```js
Dashboard.getView.then = function() {
    // You might want to put your initializations here eg. Modal initialization
};
```

## Manually fetching views
You can manually fetch views knowing the view url, you might want to only do this in an event handler.
```js
Dashboard.getView('http://site.com/dashboard/views/books');
```
You don't have to do anything else.

## Reloading views manually
You can reload your views manually by calling .reload() method of the Dashboard object.
```js
Dashboard.reload();
// Note that this does'nt reload the whole window, just the content wrapper.
```

# Events
## Binding Events to elements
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

***

# Resources
## Creating resources
To create a resource or initiate an AJAX request which creates a resource on the server, you can call the .create() method of the Actions object.

```js
Dashboard.Actions.saveCollection = function(e){
    Dashboard.Actions.create(url);
   // Note url is optional
}
```
This works gracefully if your form is wrapped within a '.modal.active'
Alternately, define the class for active modals/forms with Global.activeModal property.

```js
Dashboard.Global.activeModal = <selector>

```
Feel free to call Dashboard.Actions.create() at own convenience, DashboardJS this will look for the active form, serialise all **input**, **select** and **textarea** elements with a name attribute and initiate a POST AJAX request to the url passed to Dashboard.Actions.create().
Note that there can be only one active modal at a time.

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