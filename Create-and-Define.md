#Controllers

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