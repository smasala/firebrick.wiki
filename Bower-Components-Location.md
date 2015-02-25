If you are using the **configuration.js** requirejs module to load the dependencies. The bower component directories can be set with:

```
require.config({
    config:{
			//module name
			"configuration": {
				//variable to pass to module
				bowerPath: "/someurl"
			}
		}
	});
```