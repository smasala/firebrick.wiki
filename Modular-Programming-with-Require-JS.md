# Modules

Controllers are a good example in which you would want to modularise. 

### Example:

Create a new js called `MyController` and define a controller as follows

```
define(function(){
    return Firebrick.create("MyApp.controller.MyController", {
        //controller definitions
    });
});
```

**Note: ** `create` is called instead of `defined`, this means that the controller `init()` is also fired. The controller is also returned. This is optional. The controller can always be fetched with `Firebrick.get()` but returning the controller will pass the controller back to the requirejs function as an argument when this controller was required.