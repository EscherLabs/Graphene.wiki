### Table of Contents
#### App Data Object
  * [this.data."resource_name"](#data-resource)
  * [this.data.options](#data-options)
  * [this.data.user](#data-user)
  * [this.data.user.params](#data-user-params)
  * [this.data.user.options](#data-user-options)
  * [this.data.user.tags](#data-user-tags)
  * [this.data.user.groups](#data-user-groups)
#### MicroApp Javascript Helper Functions
  * [this.app.click](#app-click)
  * [this.app.get](#app-get)
  * [this.app.post](#app-post)
  * [this.app.put](#app-put)
  * [this.app.delete](#app-delete)
  * [this.app.refresh](#app-refresh)
  * [this.app.update](#app-update)

#### App Data Object
The app data object (as referenced by `this.data`), is available within your app's local context, and provides access to all data affiliated with your app's resources, as well as the app options and the current user.  

##### <a name="data-resource"></a>this.data."resource_name"
This is the primary way to access the data returned by your application's "pre-fetched" resources.  For example, if you have a resource called 'cats', which fetches an array of cats from a given endpoint, that data would be accessible at runtime by referencing `this.data.cats`.
*Example*
```javascript
console.log(this.data.cats)
[
  {"id":1,"name":"sad cat","url":"https://www.catster.com/wp-content/uploads/2018/05/A-gray-cat-crying-looking-upset.jpg"},
  {"id":2,"name":"tiny kitten","url":"http://origin-www.readersdigest.ca/wp-content/uploads/sites/14/2011/01/4-ways-cheer-up-depressed-cat.jpg"},
  {"id":3,"name":"belly","url":"http://sites.psu.edu/siowfa15/wp-content/uploads/sites/29639/2015/10/cat.jpg"}
]
```

##### <a name="data-options"></a>this.data.options
This is an object which contains the app's administrative options, as configured by an admin within the app instance.  Note: this is different from user options, which are defined within `this.data.user.options`.
*Example*
```javascript
console.log(this.data.options)
{"color":"blue","max_length":7}
```
##### <a name="data-user"></a>data.user
This is an object which contains all information about the currently authenticated user.  Within this object is:
* `this.data.user.unique_id`
* `this.data.user.first_name`
* `this.data.user.last_name`
* `this.data.user.email`
*Example*
```javascript
console.log(this.data.user.unique_id)
"12345"
console.log(this.data.user.first_name)
"John"
console.log(this.data.user.last_name)
"Doe"
console.log(this.data.user.email)
"jdoe@example.com"
```
##### <a name="data-user-params"></a>this.data.user.params
In addition to the standard user parameters available within data.user (above), you may additionally reference other parameters within the `data.user.params` object.  Note: This is entirely dependent upon the Graphene configuration, as these additional parameters are defined by the SSO configuration, as well as by the Graphene Group Sync APIs.  As an example, an app may reference a given user's favorite pizza topping as follows: 
*Example*
```javascript
console.log(this.data.user.params.pizza_topping)
"pepperoni"
```

##### <a name="data-user-options"></a>this.data.user.options
These are the user defined options for a given app / app instance.
*Example*
```javascript
console.log(this.data.user.options)
{"color":"blue","max_length":7}
```
##### <a name="data-user-tags"></a>this.data.user.tags
These are all of the tags associated with the currently-logged-in user.  Note: tags are assigned to users based on their group memberships, so user who is a member of the "Undergraduate" group might have a tags as follows:
*Example*
```javascript
console.log(this.data.user.tags)
status:["UG"]
```

##### <a name="data-user-groups"></a>this.data.user.groups
This is an array of group id's for the groups from which the current user is a member.
*Example*
```javascript
console.log(this.data.user.groups)
[1,3,5,7,9]
```

#### MicroApp Javascript Helper Functions
These functions (callable by `this.app.______`), are available within your app's local context, and can be helpful in providing basic interactivity and other basic functionality within your app.  
##### <a name="app-click"></a>this.app.click(selector, callback)
This function registers a callback which is triggered when a user clicks on a DOM element matching the specified selector.

| Argument         | Type | Description                                                                          |
|------------------|------|--------------------------------------------------------------------------------------|
| selector         |String| This is the CSS selector string which maps to the element that should trigger a click event |
| callback         |Function| This is the function that is called when the click event is triggered              |

##### <a name="app-get"></a>this.app.get(resource_name, data, callback_success, callback_failure?)
This function performs an AJAX request to a resource using the HTTP 'GET' verb.

| Argument         | Type | Description                                                                          |
|------------------|------|--------------------------------------------------------------------------------------|
| resource_name    |String| This is the name of the resource as defined in the micro app definition              |
| data             |Object| This is an object which contains the data to be sent.  (Data is encoded as a standard URI "query" as part of the request) |
| callback_success |Function| This is the function which will be called upon success (HTTP "200" Response Code)    |
| callback_failure |Function| This is an optional which will be called upon failure (Non "200" Response Code)     |

##### <a name="app-post"></a>this.app.post(resource_name, data, callback_success, callback_failure?)
This function performs an AJAX request to a resource using the HTTP 'POST' verb.

| Argument         | Type | Description                                                                          |
|------------------|------|--------------------------------------------------------------------------------------|
| resource_name    |String| This is the name of the resource as defined in the micro app definition              |
| data             |Object| This is an object which contains the data to be sent.  (Data is encoded as x-www-form-urlencoded data as part of the request.  The "x-www-form-urlencoded" header is sent as part of the request.) |
| callback_success |Function| This is the function which will be called upon success (HTTP "200" Response Code)    |
| callback_failure |Function| This is an optional which will be called upon failure (Non "200" Response Code)     |

##### <a name="app-put"></a>this.app.put(resource_name, data, callback_success, callback_failure?)
This function performs an AJAX request to a resource using the HTTP 'PUT' verb.

| Argument         | Type | Description                                                                          |
|------------------|------|--------------------------------------------------------------------------------------|
| resource_name    |String| This is the name of the resource as defined in the micro app definition              |
| data             |Object| This is an object which contains the data to be sent.  (Data is encoded as x-www-form-urlencoded data as part of the request.  The "x-www-form-urlencoded" header is sent as part of the request.) |
| callback_success |Function| This is the function which will be called upon success (HTTP "200" Response Code)    |
| callback_failure |Function| This is an optional which will be called upon failure (Non "200" Response Code)     |

##### <a name="app-delete"></a>this.app.delete(resource_name, data, callback_success, callback_failure?)
This function performs an AJAX request to a resource using the HTTP 'DELETE' verb.

| Argument         | Type | Description                                                                          |
|------------------|------|--------------------------------------------------------------------------------------|
| resource_name    |String| This is the name of the resource as defined in the micro app definition              |
| data             |Object| This is an object which contains the data to be sent.  (Data is encoded as x-www-form-urlencoded data as part of the request.  The "x-www-form-urlencoded" header is sent as part of the request.) |
| callback_success |Function| This is the function which will be called upon success (HTTP "200" Response Code)    |
| callback_failure |Function| This is an optional function which will be called upon failure (Non "200" Response Code)     |

##### <a name="app-refresh"></a>this.app.refresh()
This function completely refreshes the application.  This includes refetching / initializing the data, and redrawing all templates, etc.  This function accepts no parameters.  

##### <a name="app-update"></a>this.app.update(data?)
This function updates the app data object, and instructs the template rendering engine to re-render the templates (with updated data).  This function should be called whenever the app data object is updated.  Optionally, this function may accept parameters which will directly update the app data object. 

| Argument         | Type | Description                                                                          |
|------------------|------|--------------------------------------------------------------------------------------|
| data             |Object| This is an optional data object which will be merged into the existing app data object, and serves as an easy way to update the app data object without performing an additional external assignment |