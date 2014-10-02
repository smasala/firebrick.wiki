# Stores

## Creating a store

```
Firebrick.create("Myapp.stores.MyStore", {
    extend:"Firebrick.store.Base",
    url:"/data/users.json",
    root:"users",
    autoLoad:true //load on create
});
```

## Defining a store

Use `Firebrick.define` to define a store. If `autoLoad:true` (default), then the store will load when it is created with `Firebrick.create(...)`


## Using a defined store

```
Firebrick.createStore("Myapp.stores.MyStore");
```

## Create a store for "there and then" use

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