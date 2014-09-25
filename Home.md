#Welcome to the Firebrick Wiki!

Firebrick JS is a JavaScript Framework powered by jQuery, Bootstrap and Knockout JS. It allows developers to produce code in a structured manner.

If you have worked with ExtJS before, you will find some basic similarities in some cases of syntax and how you set up your application architecture. Note: unlike ExtJS this is no component library.

* app/ 
    * index.html
    * js/
        * controllers/
        * stores/
        * views/
        * app.js

## Example

[See it in action](https://github.com/smasala/firebrick/tree/master/todomvc-example)

##Usage

* Load dependencies and Firebrick in the correct order
```
    <script src="bower_components/jquery/jquery.min.js" type="text/javascript"></script>
    <script src="bower_components/knockoutjs/dist/knockout.js" type="text/javascript"></script>
    <script src="bower_components/knockout-mapping/knockout.mapping.js" type="text/javascript"></script>

    <link rel="stylesheet" href="bower_components/bootstrap/dist/css/bootstrap.css" />
    <link rel="stylesheet" href="bower_components/bootstrap/dist/css/bootstrap-theme.css" />
    <script src="bower_components/bootstrap/dist/js/bootstrap.min.js" type="text/javascript"></script>

    <link rel="stylesheet" href="bower_components/firebrick/firebrick.css" />
    <script src="bower_components/firebrick/firebrick.min.js" type="text/javascript"></script>
```
* Create you application
```
    Firebrick.ready({
        app:{
            name:"MyApp",
            path:"/js"
        },
        go:function(){
            //Do your thing
        }
    });
```