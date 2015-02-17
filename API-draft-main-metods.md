Here's a quick draft of important methods on main fittable object

### loadJSONdata( json )
This function can be used for initializing the widget or clearing and loading new data. Specify as many weeks as you want, all of them will be saved to local temporary cache and will be used when user switches between weeks. When user asks for week, that haven't been loaded here, callback will be used.  

**Returns:** nothing 

**Method parameters:**

| type 			| parameter name 	| description |
| ---- 			| -------------- 	| ----------- |
| *array / json string* | **json** 		| Array or string in JSON format, single array of week objects, respecting the [specified JSON format here](https://github.com/cvut/fittable/wiki/API-draft---JSON-kitchen-sink) |

### loadWeek( array )
This function adds one more week to local temporary cache.

**Returns:** Week object 

**Method parameters:**

| type 			| parameter name 	| description |
| ---- 			| -------------- 	| ----------- |
| *array / json string* | **week** 		| Array or JSON string of week object, respecting the [JSON format](https://github.com/cvut/fittable/wiki/API-draft---JSON-kitchen-sink) |

### allowWeekSwitching( allow, callback )
Allows user to switch between weeks and specify callback which is called for loading additional data (lazy load of week data)

**Returns:** nothing

**Method parameters:**

| type | parameter name | description |
| ---- | :------------ | ----------- |
| *boolean* | **allow** | |
| *function* | **callback**&nbsp;*(&nbsp;weeknum&nbsp;)*  |  This function is called every time the widget needs additional week data. The parameter weeknum specify the number of week, and   |
