#Firebrick JS

Firebrick JS is a JavaScript Framework powered by jQuery, Knockout JS and Require JS. It allows developers to produce code in a structured manner.

If you have worked with ExtJS before, you will find some basic similarities in some cases of syntax and how you set up your application architecture. **Note:** `unlike ExtJS this is not a component library.`

* app/ 
    * index.html
    * js/
        * controllers/
        * stores/
        * views/
        * app.js

## Example

[See it in action](http://demo.firebrickjs.com)

##Usage

###Require JS

```
	<!-- Require JS and App Start -->
	<script data-main="js/app" src="bower_components/requirejs/require.js"></script>
```

* Create you application

```
	require.config({
		paths:{
			"jquery": "../bower_components/jquery/jquery",
			"knockout": "../bower_components/knockoutjs/dist/knockout",
			"knockout-mapping": "../bower_components/knockout-mapping/knockout.mapping",
			"firebrick": "../bower_components/firebrick/firebrick"
		},
		shim:{
			"knockout-mapping": ["knockout"]
		}
	});

    require(["firebrick"], function(){
		Firebrick.ready({
			app:{
				name:"MyApp",
				path:"/js"
			},
			go:function(){
				//Do your thing
			}
		});
    });

```