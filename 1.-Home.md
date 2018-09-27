# Config & Initialization

`boolean autoReload`  
When set to true reloads the dashboard content after a successful return of `Dashboard.resources.create`  

`string content`  
The selector for the dashboard content wrapper  

After setting your configuration you need to boot DashboardJS by initializing as below
```js
Dashboard.init();
```
