#Welcome to the Firebrick Wiki!

Firebrick JS is a JavaScript Framework powered by jQuery, Bootstrap, Knockout JS and Require JS. It allows developers to produce code in a structured manner.

If you have worked with ExtJS before, you will find some basic similarities in some cases of syntax and how you set up your application architecture. **Note:** `unlike ExtJS this is not a component library.`

* app/ 
    * index.html
    * js/
        * controllers/
        * stores/
        * views/
        * app.js

## Example

[See it in action](https://github.com/smasala/firebrick/tree/master/todomvc-example)

##Usage

* Load dependencies and Firebrick in the correct order
```
	<!-- jQuery -->
	<script src="bower_components/jquery/jquery.js" type="text/javascript"></script>

	<!-- Knockout JS -->
	<script src="bower_components/knockoutjs/dist/knockout.js" type="text/javascript"></script>
	<script src="bower_components/knockout-mapping/knockout.mapping.js" type="text/javascript"></script>
	
	<!-- Bootstrap -->
	<link rel="stylesheet" href="bower_components/bootstrap/dist/css/bootstrap.css" />
		<!-- Optional Bootrstrap Theme --> 
		<link rel="stylesheet" href="bower_components/bootstrap/dist/css/bootstrap-theme.css" />
	<script src="bower_components/bootstrap/dist/js/bootstrap.min.js" type="text/javascript"></script>
	
	<!-- Firebrick JS -->
	<link rel="stylesheet" href="bower_components/firebrick/firebrick.css" />
	<script src="bower_components/firebrick/firebrick.js" type="text/javascript"></script>
	
	<!-- Require JS and App Start -- >
	<script data-main="js/app" src="bower_components/requirejs/require.js"></script>
```
* Create you application
```
    Firebrick.ready({
        app:{
            name:"MyApp",
            path:"/js"
        },
        go:function(){
            //Do your thing
        }
    });
```