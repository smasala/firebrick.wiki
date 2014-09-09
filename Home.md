#Welcome to the Firebrick Wiki!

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
            //Do you thing
        }
    });
```