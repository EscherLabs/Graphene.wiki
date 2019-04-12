#### App UI Interactivity
##### app.click(selector, callback)
This function registers a callback which is triggered when a user clicks on a DOM element matching the specified selector.

| Argument         | Type | Description                                                                          |
|------------------|------|--------------------------------------------------------------------------------------|
| selector         |String| This is the CSS selector string which maps to the element that should trigger a click event |
| callback         |Function| This is the function that is called when the click event is triggered              |

#### HTTP Ajax Requests
These are methods which perform HTTP AJAX requests against micro app defined resources.  
##### app.get(resource_name, data, callback_success, callback_failure?)
This function performs an AJAX request to a resource using the HTTP 'GET' verb.

| Argument         | Type | Description                                                                          |
|------------------|------|--------------------------------------------------------------------------------------|
| resource_name    |String| This is the name of the resource as defined in the micro app definition              |
| data             |Object| This is an object which contains the data to be sent.  (Data is encoded as a standard URI "query" as part of the request) |
| callback_success |Function| This is the function which will be called upon success (HTTP "200" Response Code)    |
| callback_failure |Function| This is an optional which will be called upon failure (Non "200" Response Code)     |

##### app.post(resource_name, data, callback_success, callback_failure?)
This function performs an AJAX request to a resource using the HTTP 'POST' verb.

| Argument         | Type | Description                                                                          |
|------------------|------|--------------------------------------------------------------------------------------|
| resource_name    |String| This is the name of the resource as defined in the micro app definition              |
| data             |Object| This is an object which contains the data to be sent.  (Data is encoded as x-www-form-urlencoded data as part of the request.  The "x-www-form-urlencoded" header is sent as part of the request.) |
| callback_success |Function| This is the function which will be called upon success (HTTP "200" Response Code)    |
| callback_failure |Function| This is an optional which will be called upon failure (Non "200" Response Code)     |

##### app.put(resource_name, data, callback_success, callback_failure?)
This function performs an AJAX request to a resource using the HTTP 'PUT' verb.

| Argument         | Type | Description                                                                          |
|------------------|------|--------------------------------------------------------------------------------------|
| resource_name    |String| This is the name of the resource as defined in the micro app definition              |
| data             |Object| This is an object which contains the data to be sent.  (Data is encoded as x-www-form-urlencoded data as part of the request.  The "x-www-form-urlencoded" header is sent as part of the request.) |
| callback_success |Function| This is the function which will be called upon success (HTTP "200" Response Code)    |
| callback_failure |Function| This is an optional which will be called upon failure (Non "200" Response Code)     |

##### app.delete(resource_name, data, callback_success, callback_failure?)
This function performs an AJAX request to a resource using the HTTP 'DELETE' verb.

| Argument         | Type | Description                                                                          |
|------------------|------|--------------------------------------------------------------------------------------|
| resource_name    |String| This is the name of the resource as defined in the micro app definition              |
| data             |Object| This is an object which contains the data to be sent.  (Data is encoded as x-www-form-urlencoded data as part of the request.  The "x-www-form-urlencoded" header is sent as part of the request.) |
| callback_success |Function| This is the function which will be called upon success (HTTP "200" Response Code)    |
| callback_failure |Function| This is an optional function which will be called upon failure (Non "200" Response Code)     |

#### Manage App State
These are methods manage the state of the app (updating data, fetching / refetching data, refreshing the app, etc)

##### app.refresh()
This function completely refreshes the application.  This includes refetching / initializing the data, and redrawing all templates, etc.  This function accepts no parameters.  

##### app.update(data?)
This function updates the app data object, and instructs the template rendering engine to re-render the templates (with updated data).  This function should be called whenever the app data object is updated.  Optionally, this function may accept parameters which will directly update the app data object. 

| Argument         | Type | Description                                                                          |
|------------------|------|--------------------------------------------------------------------------------------|
| data             |Object| This is an optional data object which will be merged into the existing app data object, and serves as an easy way to update the app data object without performing an additional external assignment |