#Views

Views in Firebrick use Rivets JS templating

Unlike controllers and stores etc, you cannot define a view in the same way using `Firebrick.define(name, config)`.

## Create a View
Firstly create your rivet template and save the file as an .html

Create the view by calling:

```
    Firebrick.createView("MyApp.views.MyView", {
        data:{},// data you wish to bind to the view - this data is automatically converted into a store with records
        controller: this, //controller you wish to bind to the view
        target:"div#viewholder", //where you wish to render the view - simple jquery selector or object
        autoRender: true || false 
    });
```

## Defining a Template

How to define a view template please visit [Rivetjs.com](http://www.rivetsjs.com)