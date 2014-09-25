#Views

Views in Firebrick use Knockout JS templates

Unlike controllers and stores etc, you cannot define a view in the same way using `Firebrick.define(name, config)`.

## Create a View
Firstly create your KO template and save the file as an .html

Create the view by calling:

```
    Firebrick.createView("MyApp.views.MyView", {
        store:{}, //JS object or store your wish to bind to your tpl
        target:"div#viewholder", //where you wish to render the view - simple jquery selector or object
        autoRender: true || false 
    });
```

## Defining a Template

How to define a view template please visit [Knockoutjs.com](http://knockoutjs.com/)