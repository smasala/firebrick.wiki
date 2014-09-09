#Welcome to the Firebrick Wiki!

Firebrick JS is a JavaScript Framework powered by jQuery and Rivets. It allows developers to produce code in a structured manner.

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

* Load jQuery and Rivets and Firebrick in the correct order
```
    <script src="jquery.js"></script>
    <script src="rivet.js"></script>
    <script src="firebrick.js"></script>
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