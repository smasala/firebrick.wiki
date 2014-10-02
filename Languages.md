#Multilingual support

Since v0.5.0, Firebrick supports applications which wish to make use of multilingual support. With Firebrick and Knockout JS you are able to change the language on-the-fly!

Language keys are populated using the `lang` property on `Firebrick.ready(..)`

Eg:
```
Firebrick.ready({
    lang:"data/languages.json"
});
```
or
```
lang: Firebrick.createStore({
            url:"data/languages.json",
            ....
})
```

##Language JSON Structure
The json file or url call should be structured like the following example:
```
{
    "en":{
         "mykey1": "Hello",
         "mykey2": "Goodbye"
    },
    "de":{
          "mykey1": "Hallo",
          "mykey2": "Aufwiedersehen"
    }
    ... more languages ....
}
```

##Populating Templates

Now to get the language text into your Knockout Template simply use the following setup
```
<span data-bind="text: fb.text('mykey1')></span>"
```

Depending on the language the span above will be filled with either `Hello` or `Hallo`.

##Change language

In order to change the language simply call the following Firebrick command

```
Firebrick.languages.setLang("de")
```

Without reloading the page... Knockout will automatically change the text in your browser