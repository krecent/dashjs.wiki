## Binding events
Use `Dashboard.events.bind` method to bind events to elements, without this or any other library for delegated events, your events won't fire on elements within your **Contents Wrapper** since they are added asynchronously.  
**Syntax**
```js
Dashboard.events.bind(event, parentSelector, elementSelector, listener(e) {});
```

**Parameters**  
`event`  
&nbsp; The DOM event to bind  

`parentSelector`  
&nbsp; Selector of any parent element guaranteed present immediately after DOMContentLoaded  

`elementSelector`  
&nbsp; Selector of element to bind the event to  

`listener`  
&nbsp; A callback function to be called on event firing.  

**Example**
```js
Dashboard.events.bind('click', 'body', '#content .users li', function(e) {
    console.log(e, this);
});
```
Note that you can access the actual e.currentTarget via the `this` reference.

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
You can bind data stored in the DOM to other placeholders or even form elements easily with `Dashboard.bindMany`, to set up a relationship, use the HTML attribute `data-name` passing the same value for corresponding placeholders.

**Syntax**  
```js
Dashboard.bindMany(bindFrom, placeholderElement);
```

**Parameters**  
`bindFrom`  
&nbsp; The element from which data will be copied, contains child elements with `data-name` attributes  
 
`placeholderElement`  
&nbsp; The element which data will be copied to, contains child elements with `data-name` attributes  

**Example**  
HTML content
```html
<ul id='dropdown'>
    <li>
        <em data-name="sender">Paul Duse</em> 
        <a data-name="content">Hello World!</a>
    </li>
    <li>
        <em data-name="sender">John Doe</em> 
        <a data-name="content">Hello All!</a>
    </li>
</ul>

<div id="view-notes" class="bind-to">
    <div class="content">
        <h6 data-name="sender"></h6>
        <p data-name="content"></p>
    </div>
</div>
```

Javascript content
```js
Dashboard.events.bind('click', 'body', '#dropdown li', function(e) {
    Dashboard.bindMany(this, document.querySelector('#view-notes'));
});
```
Realize what really matters is the `data-name` attribute, your HTML structure doesn't matter, as well as the type of element. This is very useful when you have a list of items with lots of embedded data and want to expand that data in a viewer/modal or even pre-fill a form with that data for editing