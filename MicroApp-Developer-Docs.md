#### App Interactivity
##### app.click(selector, callback)
This function registers a callback which is triggered when a user clicks on a DOM element matching the specified selector.
| Argument         | Description                                                                          |
|------------------|--------------------------------------------------------------------------------------|
| selector         | This is the CSS selector string which maps to the element that should trigger a click event |
| callback         | This is the function that is called when the click event is triggered                |


#### HTTP Ajax Requests
These are methods which perform HTTP AJAX requests against micro app defined resources.  
##### app.get(resource_name, data, callback_success, callback_failure)
This function performs an AJAX request to a resource using the HTTP 'GET' verb.
| Argument         | Description                                                                          |
|------------------|--------------------------------------------------------------------------------------|
| resource_name    | This is the name of the resource as defined in the micro app definition              |
| data             | This is an object which contains the data to be sent.  (Data is encoded as a standard URI "query" as part of the request) |
| callback_success | This is the function which will be called upon success (HTTP "200" Response Code)    |
| callback_failure | This is the function which will be called upon failure (Non "200" Response Code)     |
##### app.post
This function performs an AJAX request to a resource using the HTTP 'POST' verb.
| Argument         | Description                                                                          |
|------------------|--------------------------------------------------------------------------------------|
| resource_name    | This is the name of the resource as defined in the micro app definition              |
| data             | This is an object which contains the data to be sent.  (Data is encoded as x-www-form-urlencoded data as part of the request.  The "x-www-form-urlencoded" header is sent as part of the request.) |
| callback_success | This is the function which will be called upon success (HTTP "200" Response Code)    |
| callback_failure | This is the function which will be called upon failure (Non "200" Response Code)     |
##### app.put
This function performs an AJAX request to a resource using the HTTP 'PUT' verb.
| Argument         | Description                                                                          |
|------------------|--------------------------------------------------------------------------------------|
| resource_name    | This is the name of the resource as defined in the micro app definition              |
| data             | This is an object which contains the data to be sent.  (Data is encoded as x-www-form-urlencoded data as part of the request.  The "x-www-form-urlencoded" header is sent as part of the request.) |
| callback_success | This is the function which will be called upon success (HTTP "200" Response Code)    |
| callback_failure | This is the function which will be called upon failure (Non "200" Response Code)     |
##### app.delete
This function performs an AJAX request to a resource using the HTTP 'DELETE' verb.
| Argument         | Description                                                                          |
|------------------|--------------------------------------------------------------------------------------|
| resource_name    | This is the name of the resource as defined in the micro app definition              |
| data             | This is an object which contains the data to be sent.  (Data is encoded as x-www-form-urlencoded data as part of the request.  The "x-www-form-urlencoded" header is sent as part of the request.) |
| callback_success | This is the function which will be called upon success (HTTP "200" Response Code)    |
| callback_failure | This is the function which will be called upon failure (Non "200" Response Code)     |