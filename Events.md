#Events

There are various forms of events that can be listened on and fired within Firebrick

##Application wide

Application wide events can listened and fired using

Listen:
```
    Firebrick.addListener("myEvent", function(args){
        //Do your thing
    });
```

Fire:
```
    Firebrick.fireEvent("myEvent", args...);
```

##jQuery Events

The traditional method of listening to jQuery events is as always still possible `$(selector).on(name, function)` but you can also listen for these events within a controller.

### Controller

```
init:function(){

    this.app.on({
        "#myselector":{
            click:this.whenClick,
            furtherEvents:this.someFunction
        },
        scope:this
    }),

    whenClick:function(event, element){
        console.info("something has been clicked");
    }

}
```

##Class Based
All objects that extend from `Firebrick.class.Base` also have the ability to set listeners and fireevents

```
myController.on("myEvent", someMethod);
myController.fireEvent("myEvent", args...);
```
### Classes with events
* Controllers
* Views
* Stores
    * Records
