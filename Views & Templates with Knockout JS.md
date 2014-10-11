#Views & Templates

Views in Firebrick use Knockout JS templates

Unlike controllers and stores etc, you cannot define a view in the same way using `Firebrick.define(name, config)`.

## Create a View
Firstly create your KO template and save the file as an .html

Create the view by calling:

```
    Firebrick.createView("MyApp.views.MyView", {
        store:{}, //JS object or store your wish to bind to your tpl (optional)
        target:"div#viewholder", //where you wish to render the view - simple jquery selector or object
        autoRender: true || false (defaults true)
    });
```

`createView()` and `defineView()` are shorthand functions of:
```
    Firebrick.{create|define}("MyApp.view.MyView", {
        extend:'Firebrick.view.Base',
        ....
    });
```


### Sub-views

Since v0.5.0, sub views are supported by Firebrick.js. What is a subview? A sub view is a view that is dependant on another view loading first.

The parameter `subViews` takes a `string`, `array of strings`, `view object` or an `array of view objects`

**Note:** when passing an array - you can mix it between `strings` and `view objects`

Example:
```
    Firebrick.createView("MyApp.views.MyView", {
        target:"div#viewholder", //where you wish to render the view - simple jquery selector or object
        subViews:Firebrick.defineView("MyApp.view.Form", {
             target: "div#viewholder .viewholdercontent",
             store: ...
        })
    });
```

**Note:** 
* `subViews` are to be `defined` not `created`. When the parent view has been created it will initialise all the subViews automatically. 
* `subViews` declared just by name are loaded but not rendered as no target has been given. These views can be accessed at a later time with `Firebrick.get( ... )`

Example:
```
    Firebrick.createView("MyApp.views.MyView", {
        target:"div#viewholder", //where you wish to render the view - simple jquery selector or object
        subViews:"MyApp.view.Form"
    });
```
Get `"MyApp.view.Form"` view:

`Firebrick.get("MyApp.view.Form")` or via its parent `Firebrick.get("MyApp.views.MyView").subViews`


## Accessing the View

if you need to access the view (created) at any time, you can do so by calling

```
Firebrick.get("MyApp.views.MyView");
```

## Re-Render An Unbound/Already Created View

If you have created a view and it has been `unbound` from the dom and you wish to re-render the view, call `Firebrick.get("MyApp.views.MyView").render()`

## Defining a Template

In Firebrick, Knockout templates are defined in separate HTML files. As shown above these templates are then loaded by called `Firebrick.createView(...)`.

How to define a knockout template please visit [Knockoutjs.com](http://knockoutjs.com/)