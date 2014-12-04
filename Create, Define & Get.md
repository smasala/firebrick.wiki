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
            this.callParent(arguments); //important
        }
    });
```

## Extending a defined class
Extend defined/created classed with the parameter `extend`:

```
var a = Firebrick.define("A", {
      name: "bob",
      age: 120
});

var b = Firebrick.create("B", {
      extend:"A",
      surname: "xyz",
      age: 50 //overwrites A.age
});

console.info(b)

/*** output ***/
Object{
    _classname: "B"	
    age: 50	
    extend: "A"	
    name: "bob"	
    surname: "xyz"
    __proto__: Object { name="bob", age=120, _classname="A"}
}
```