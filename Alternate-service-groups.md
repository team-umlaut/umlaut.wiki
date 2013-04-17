**Forthcoming in Umlaut 3.1**

You define your Umlaut services in your `./config/umlaut_services.yml`

At the most basic, you have one single list of services in there, under a top-level key `default`. 

However, what if you want different sets of services to apply to different requests? Umlaut supports a feature we call 'service groups' for this. In addition to the 'default' group, you can define other groups in umlaut_services.yml. Here's an example with two other groups, we'll call group1 and group2. 


~~~yaml
default:
  sfx:
    type: SFX
    base_url: http://mysfx.univ.edu/sfxlcl41
group1:
  special_service:
    type: Something
  more_special:
    type: Other
group2:
   additional_service:
     type: Something
~~~~

A usual request will use just the services in the `default` group, but ignore those in `group1` and `group2`. However, you can use the `umlaut.service_group` URL parameter to change which service groups are included. 

The "&umlaut.service_group" parameter can accept either a single group name, a comma-seperated list of group names (with comma URI-escaped in literal URI of course), or be submitted as a Rails-style array parameter.

* **Add in services from an additional group**, `http://umlaut.tld/resolve?issn=X...&umlaut.service_group=group1`: Will have all the services in `default` _plus_ those listed under `group1`. 
* **Add in more than one group**, use commas, such as `group1,group2`, except they need to be properly URI-encoded in a query string of course:  `http://umlaut.tld/?resolve?issn=X...&umlaut.service_group=group1%2Cgroup2`, will include default plus _both_ group1 and group2. 
  * Or use Rails-style array param for multiple values, that works fine too. `[]` is URI-escaped as `"%5B%5D`: `&umlaut.service_group%5B%5D=group1&umalut.service_group%5B%5D=group2`
* **Turn off default, in favor of another groupor groups**, use the special token `-default` again URL-encoded of course. `http://umlaut.tld/resolve?issn=X...&umlaut.service_group=-default%2Cgroup2`

### Umlaut request caching and umlaut.service_group

The umlaut.service_group parameter **is** taken account in Umlaut request caching. If a user requests `/resolve?issn=12345678` and presses reload in their browser, they will generally see the already completed request again.  However, if they request `/resolve?issn=12345678&umlaut.service_group=something`, the request will be re-run with the specified service_group parameter. 

### Permalinks and umlaut.service_group

The umlaut.service_group parameter _is_ encoded in a permalink.  If you make the request `/resolve?issn=12345678&umlaut.service_group=foo`, and receive for it the permalink `http://umlaut.tld/go/873` -- requesting that permalink will redirect you to your complete original request, including the umlaut.service_group parameter. 

### Requesting a non-existing service group parameter

At the moment, if you issue a request for an umlaut.service_group=no_such_group value that does not exist in your `umlaut_services.yml`, umlaut will just silently ignore it. (Should it raise instead?)

### Custom and implicit service_group lookup

The built-in feature supports explicitly specifying service groups in the URL. 

However, you may want to calculate service_groups based on some other aspect of the request, such as IP address, or an app-specific logged in user's attributes.  Or you may want to support URL query parameters that group different configuration-specified groups together in complicated ways. 

At the moment, the recommended way to do this is to add a Rails before_filter to your local `umlaut_controller.rb`, that, if no `params["umlaut.service_group"]` is set, determines through your own custom logic what the appropriate base `umlaut.service_group` value is, and the **redirect** the user to the URL with the approrpriate base `umlaut.service_group`. 
 