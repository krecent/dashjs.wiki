## Loading views
To fetch views or pages from the server and add it to your dashboard, add class `view-anchor` to your view anchors via the HTML `class` attribute. Add a `data-href` attribute to the anchors (_any other element will work_) setting to the absolute path to the views. You can optionally add a `data-name` attribute which will be useful when trying to access which view has been fetched inside the `Dashboard.getView.then` handler.
```html
<li class="view-anchor" data-name="books" data-href="dashboard/view/books">Books</li>
<li class="view-anchor" data-name="users" data-href="dashboard/view/users">Users</li>
```
You can also use **any** class other than `view-anchor` or even any selector to define your view anchors. To do this set the viewSelector config in your script.

```js
Dashboard.init({
    viewSelector: '.side-panel ul.nav li',
});

// OR

Dashboard.config.viewSelector = '.side-panel ul.nav li';
```
## Content
You need to tell DashJS which **wrapper element** in your html should contain fetched views. By default `#content` will work gracefully without any config. You can use any other element, just set the config as shown below.
```js
Dashboard.init({
    content: 'div.contents',
});

// OR

Dashboard.config.content = 'div.contents';
```
Note that this wrapper's content will be **completely** replaced with the contents from fetched views.

## Extending Dashboard.getView
In the process of fetching views, you might want to do something like show a message or a progress bar. To do that, define a progress callback via `Dashboard.getView.progress` as shown below.
```js
Dashboard.getView.progress = function(xhr, event, element) {
    // You have access the @xhr object here and progress @event object
    // The clicked view anchor is available via @element
}
```


If you simply want to execute some callback after DashJS is done fetching views, define a callback via `Dashboard.getView.then` as shown below.
```js
Dashboard.getView.then = function(view, wrapper, content) {
    var xhr = this;
    // Initializations here
};
```

**Parameters**  
`view`
* The data-name attribute of the fetched view's _anchor element_ if any

`wrapper`
* The content wrapper DOM element

`content`
* The raw content returned from the request

## Manually fetching views
There are two ways to manually fetch views, first is by index, pass the _index of view anchor element_ to `Dashboard.getView`, note that index is 0 based and is according to your html structure.  
**HTML**
```html
<li class="view-anchor" data-name="books" data-href="dashboard/view/books">Books</li>
<!-- index 0 -->
<li class="view-anchor" data-name="books" data-href="dashboard/view/users">Users</li>
<!-- index 1 -->
```
**Javascript**  
```js
Dashboard.getView(1);
```  
Second is by URL, pass the URL of the view to be fetched to `Dashboard.getView`  
```js
Dashboard.getView('/dashboard/views/songs');
```  
## Reloading views manually
You can reload your views manually by calling `Dashboard.reload`. Note that this doesn't reload the entire dashboard, just the content wrapper will be reloaded.
```js
Dashboard.reload();
```