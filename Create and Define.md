#Controllers

## Creating a class of some type

When creating a controller, store or view - the name of the class is also that of its path.

For example:

```
    FireBrick.create("MyApp.controllers.MyController");
```

Will load the file under the following path:
```
    /{MyApp}/controllers/MyController.js
````
`{MyApp}` will be replaced with that specified in Firebrick.ready

##Defining Controllers

```
    Firebrick.define("MyApp.controllers.MyController",{
        extends:"Firebrick.controller.Base",
        //Init function is called when creating the controller Firebrick.create() or if it is a requirement in Firebrick.ready()
        init:function(){
            this.app.on({
                "jquery selector":{
                     jqueryEventName:this.myFunctionInThisController
                 },
                 scope:this
            })
            this.callParent();
        }
    });
```

##Create a Controller

`Firebrick.create("MyApp.controller.MyController");` will load the controller and call the init function