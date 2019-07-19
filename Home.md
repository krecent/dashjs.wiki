### Overview  
Welcome to the **DashJS** documentation, let's get started.  
DashJS has been designed to make building dashboard based applications easy, however it can be used to build all kinds of web apps. See links below.

### Design
DashJS is designed for apps that are fully asynchronous i.e. all requests including view/html requests are AJAX based. All functionality is wrapped within the `Dash` object and thus all calls are made via this object e.g. `Dash.bind(...)` to bind a delegated event to an element.  

### Configuration
DashJS has a few options that you can manually configure, however note that configuration is optional. Find more info [here](https://github.com/krecent/dashjs/wiki/Configuration).

### Layout
Every application has a main menu bar/side navigation of some sort. Although designs differ broadly DashJS makes it a breeze to build apps that change their content asynchronously based on a view item a user clicks, DashJS will fetch the view from the location you specify and render it in a _container_ you specify replacing it's contents completely, so you don't have to worry about the logic and housekeeping needed to achieve this functionality. This has been covered [here](https://github.com/krecent/dashjs/wiki/Views).
***

[Configuration](https://github.com/krecent/dashjs/wiki/1.-Configuration)  
[Fetching Views](https://github.com/krecent/dashjs/wiki/2.-Views)  
[Handling Events](https://github.com/krecent/dashjs/wiki/3.-Events)  
[Working with Forms & Resources](https://github.com/krecent/dashjs/wiki/4.-Forms-&-Resources)  
[Server Request / API Calls](https://github.com/krecent/dashjs/wiki/5.-Requests)  
[Utilities](https://github.com/krecent/dashjs/wiki/6.-Utilities)  