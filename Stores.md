#Stores

##Create or Define

The same way controllers are created or defined, use `Firebrick.create()` or `Firebrick.define()` to create/define your store. Remember `create()` will fire the `init` function on completion.

## Using Stores

Once you have created your store and required it with an AMD loader (if the store is defined in a separate file) you can get the store instance with `Firebrick.createStore("thestorename", { extra optional parameters})`

##Example

`js/stores/MyStore.js` looks like:

```
Firebrick.define("Myapp.stores.MyStore", {
    extend:"Firebrick.store.Base",
    url:"/data/users.json",
    root:"users",
    autoLoad:true //load on create
});
```

When I need the store I can call it:

```
Firebrick.createStore("Myapp.stores.MyStore", {optional extras I need});
```

If I just want to get the instance of the defined/created store I can also use:

```
var store = Firebrick.get("Myapp.stores.MyStore");
store.load();
```

## Create a store for "there-and-then" usage

Sometimes it is handy to have a store object but populate it with data on client side and not through an Ajax request. This can be done by calling `createStore` and not passing a `name`.

Example:
```
Firebrick.createStore({
    data:{
        name: "bob",
        age: 120
    }
});
```