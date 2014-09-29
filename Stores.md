# Stores

## Creating a store

```
Firebrick.create("Myapp.stores.MyStore", {
    extend:"Firebrick.store.Base",
    url:"/data/users.json",
    root:"users",
    autoLoad:true
});
```

## Using a defined store

```
Firebrick.createStore("Myapp.stores.MyStore");
```