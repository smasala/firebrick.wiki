#On Ready

As seen on the first page, in order to get your application start `Firebrick.ready()` is called.

## Configurations

```
Firebrick.ready({
    go:function(){}, //callback that is called on document ready
    app:{
        name: string, //name of the app
        path: string //path of the app
    },
    autoRender: boolean, //whether to call first view automatically  "{app.name}.view.Index",
    require:[strings] //names of classes you wish to create at the start of the application
});
```