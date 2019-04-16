This document details how to configure Graphene for use with CAS Single-Sign-On, as well as how to map user parameters to Graphene during sign-on.  

#### CAS Hostname*
This is the hostname of your CAS Server.

_Example:_ `cas.example.com`
#### CAS Real Hosts:* 
This is / These are the hostname(s) of your CAS Server and is used when SAML is active to help protect against DOS attacks.  If using load balanced hosts, separate each with a comma.

_Example:_ `cas.example.com`
#### CAS URI:* 
This is the URI for CAS on the CAS Server.

_Example:_ `/cas`
#### CAS Port:*
This is the port that CAS listens on (http/port 80 vs. https/port 443)

_Example:_ `HTTPS (443)`
#### CAS Login URL:
This is the full CAS Login URL.  

If this is left blank, the login url is assumed to be:
`http(s)://[CAS Hostname][CAS URL]/login`

_Example:_ `https://cas.example.com/cas/login`
#### CAS Logout URL: 
This is the full CAS Logout URL.  

If this is left blank, the logout url is assumed to be:
`http(s)://[CAS Hostname][CAS URL]/logout`

_Example:_ `https://cas.example.com/cas/logout`
#### CAS Enable SAML:
This will either enable CAS SAML1 logons (Enabled) or fall back on default CAS logins (Disabled).  With this option enabled, it is possible to expose multiple user attributes to Graphene during the authentication process.  If this is disabled, only the username field is returned from CAS.

Note: If this is disabled, the authenticated user's username (as it is returned by CAS) is exposed via a "username" variable.  If used in conjunction with the "External User Lookup", the "username" field will be sent as a GET/POST variable to that endpoint.  Alternatively, or in addition, it is possible to map the "username" field directly to a Graphene user's unique_id by using the standard {{username}} mustache syntax is the "unique_id" field below.

_Example:_ `Enabled`
#### External User Lookup: 
If enabled, this allows the login process to supplement the user attributes available to Graphene by performing an external attribute lookup.  During this process, all attributes received from the login process are sent to the User Lookup URL (below), and the JSON Object returned is merged into the available user attributes array.

_Example:_ `Enabled`
#### External User Lookup URL: 
This is the URL used to look up additional user attributes.

_Example:_ `https://example.com/userlookup`
#### External User Lookup Verb: 
This is the HTTP Verb (GET/POST) which is used to look up additional user attributes.

_Example:_ `GET`
#### Email:
This is a "mustache" representation of the email address field as it will be mapped to a user object within Graphene.  To create a username, you may user any available mustache syntax against any of the user attributes as made available from the SSO Login, or as part of the external user lookup process.  

_Example 1:_ {{email_address}}
Example 1 assumes that the email_address field is exposed via CAS (with SAML enabled), or via an additional user 
 attribute lookup using CAS (without SAML).

_Example 2:_ {{username}}@binghamton.edu
Example 2 assumes that 
#### First Name: 
{{SPRIDEN_FIRST_NAME}}
#### Last Name: 
{{SPRIDEN_LAST_NAME}}
#### Unique ID: 
{{username}}
#### CAS Data Map
 
Name: 
other
Value: 
{{SPRIDEN_ID}}
