# Config & Initialization

boolean `autoReload`  
When set to true reloads the dashboard content after a successful return of `Dashboard.resources.create`  

string `content`  
The selector for the dashboard content wrapper  

After setting your configuration you need to boot DashboardJS by initializing as below
```js
Dashboard.init();
```

# Views
## Loading views
To fetch views from the server and add it to your dashboard, add class `view-anchor` to your view anchors via the `class` HTML attribute. Add a `data-href` attribute to the anchors (_any other element will work_) setting to the absolute path to the views.
```html
<li class="view-anchor" data-href="dashboard/view/books">Books</li>
<li class="view-anchor" data-href="dashboard/view/users">Users</li>
```
You can also use **any** class other than `view-anchor` or even any selector to define your view anchors. To do this set the viewSelector config in your script.

```js
Dashboard.config.viewSelector = '.side-panel ul.nav li';
```
## Content
You need to tell DashboardJS which **wrapper** element in your html should contain fetched views. By default `#content` will work without any setup. You can use any other element, just set the config that as shown below.
```js
Dashboard.config.content = 'div.contents'
```
Note that this wrapper's content will be completely replaced with the contents from fetched views.

## Extending Dashboard.getView
In the process of fetching and showing views, you might want to do something like show a message or a progress bar. To do that, extend `Dashboard.getView` as shown below.

```js
Dashboard.getView.progress = function(xhr) {
    //You have access the xhr object here
}
```
Note that if you define a `.onreadystatechange` handler within `Dashboard.getView.progress`, you would have to manually call `Dashboard.viewReadyStateChange`
```js
Dashboard.getView.progress = function(xhr) {
    xhr.onreadystatechange = function () {
        // xhr state change stuff
    }
    Dashboard.viewReadyStateChange(xhr);
}
```

If you simply want to execute some callback after DashboardJS is done fetching views, define a callback via `Dashboard.getView.then` as shown below.
```js
Dashboard.getView.then = function(wrapper, content) {
    // Some initializations here
};
```

## Manually fetching views
You can manually fetch views knowing the view url.
```js
Dashboard.getView('/dashboard/views/songs');
```

## Reloading views manually
You can reload your views manually by calling `Dashboard.reload`. Note that this doesn't reload the entire dashboard, just the content wrapper will be reloaded.
```js
Dashboard.reload();
```