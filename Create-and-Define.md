#Controllers

## Creating a class of some type

Classes (Stores, Controller or Custom Class) can be created with the following functions:

```
Firebrick.create("MyClass", { .. optional configuration .. }); //init() is called after creation
Firebrick.define("MyClass", { .. optional configuration .. });
```

## Getting a defined or created class

Calling `Firebrick.create()` with the same name of an already defined/created class will not create a new one but will call `init()` on that class again

Another way to simply return the class it to use `Firebrick.get("nameofclass")`

##Defining/Creating Controllers

```
    Firebrick.{create|define}("MyApp.controllers.MyController",{
        extend:"Firebrick.controller.Base",
        init:function(){
            this.app.on({
                "jquery selector":{
                     jqueryEventName:this.myFunctionInThisController
                 },
                 scope:this
            })
            this.callParent(); //important
        }
    });
```

## Extending a defined class
When creating a class using `Firebrick.create()`, the second parameter `config` can be used to extend the class that was defined by the same name.

```
    Firebrick.create("MyApp.controller.MyController", {
        init: function(){
             //here I will write my newly overwritten init function procedure
        }
        ... // inherited from MyController
    });
```