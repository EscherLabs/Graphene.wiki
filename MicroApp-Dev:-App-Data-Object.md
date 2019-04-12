The app data object (as referenced by `this.data`), is available within your app's local context, and provides access to all data affiliated with your app's resources, as well as the app options and the current user.  

| Table of Contents |
|-------------------|
| [this.data."resource_name"](#data-resource) |
| [this.data.options](#data-options) |
| [this.data.user](#data-user) |
| [this.data.user.params](#data-user-params) |
| [this.data.user.options](#data-user-options) |
| [this.data.user.tags](#data-user-tags) |
| [this.data.user.groups](#data-user-groups) |

## <a name="data-resource"></a>this.data."resource_name"
This is the primary way to access the data returned by your application's "pre-fetched" resources.  For example, if you have a resource called 'cats', which fetches an array of cats from a given endpoint, that data would be accessible at runtime by referencing `this.data.cats`.

**Example:**
```javascript
console.log(this.data.cats)
[
  {"id":1,"name":"sad cat","url":"https://www.catster.com/wp-content/uploads/2018/05/A-gray-cat-crying-looking-upset.jpg"},
  {"id":2,"name":"tiny kitten","url":"http://origin-www.readersdigest.ca/wp-content/uploads/sites/14/2011/01/4-ways-cheer-up-depressed-cat.jpg"},
  {"id":3,"name":"belly","url":"http://sites.psu.edu/siowfa15/wp-content/uploads/sites/29639/2015/10/cat.jpg"}
]
```

## <a name="data-options"></a>this.data.options
This is an object which contains the app's administrative options, as configured by an admin within the app instance.  Note: this is different from user options, which are defined within `this.data.user.options`.

**Example:**
```javascript
console.log(this.data.options)
{"color":"blue","max_length":7}
```
## <a name="data-user"></a>this.data.user
This is an object which contains all information about the currently authenticated user.  Within this object is:
* `this.data.user.unique_id`
* `this.data.user.first_name`
* `this.data.user.last_name`
* `this.data.user.email`

**Example:**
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
## <a name="data-user-params"></a>this.data.user.params
In addition to the standard user parameters available within data.user (above), you may additionally reference other parameters within the `data.user.params` object.  Note: This is entirely dependent upon the Graphene configuration, as these additional parameters are defined by the SSO configuration, as well as by the Graphene Group Sync APIs.  As an example, an app may reference a given user's favorite pizza topping as follows: 

**Example:**
```javascript
console.log(this.data.user.params.pizza_topping)
"pepperoni"
```

## <a name="data-user-options"></a>this.data.user.options
These are the user defined options for a given app / app instance.

**Example:**
```javascript
console.log(this.data.user.options)
{"color":"blue","max_length":7}
```
## <a name="data-user-tags"></a>this.data.user.tags
These are all of the tags associated with the currently-logged-in user.  Note: tags are assigned to users based on their group memberships, so user who is a member of the "Undergraduate" group might have a tags as follows:

**Example:**
```javascript
console.log(this.data.user.tags)
status:["UG"]
```

## <a name="data-user-groups"></a>this.data.user.groups
This is an array of group id's for the groups from which the current user is a member.

**Example:**
```javascript
console.log(this.data.user.groups)
[1,3,5,7,9]
```
