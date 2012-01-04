Umlaut has a full http API response for a /resolve action, containing pretty much all the information there is about the request, in XML or JSON. 

However, for most cases, this is overkill, and you probably want the [[HTML Snippet Response API]], or the [[JQuery Content Utility]].  But if you really do want the full API response, read on. 

## Accessing the API

The api can be accessed at the resolve/api action. For instance, if your umlaut is at umlaut.somewhere.edu/, `http://umlaut.somewhere.edu/resolve/api?`

Append an OpenURL context object to that URL. POST is also supported, including XML formatted context objects. You can also include the usual umlaut directive parameters. 

This is exactly what you'd send to the ordinary Umlaut link resolver base url for link resolver service in html; you are just replacing `/resolve?` with `/resolve/api?`

By default, the API returns XML. To return json instead, include:

    &umlaut.response_format=json

To return jsonp, wrapped in a javascript procedure call:

    &umlaut.response_format=jsonp&umlaut.jsonp=desiredJavascriptFunctionName


## API Response

Includes:

### `<request_id>`

```xml
<request_id>701544</request_id>
```

Umlaut's internal request id. API clients usually don't need this, but can be useful if you want a unique identifier for this OpenURL request. May also be useful if you want to call other Umlaut actions on this same OpenURL request, ensuring that Umlaut matches to the same request, by including `&umlaut.request_id` in your request.

### `<context_object_xml>`

Contains an OpenURL context object in XML serialization. May include enhanced citation metadata from Umlaut.

### `<complete>`

When accessing Umlaut over an API, it's important to realize that the initial response from Umlaut may not include all Umlaut information. Umlaut continues to run services in the background that can generate responses and enhance metadata. `<complete>` will contain `true` or `false` depending on whether background services are still executing. Further elements in the response provide information on what is still executing, and how to retrieve further information. 



### `<in_progress>`

```xml
<in_progress>
    <refresh_url>http://findit.library.jhu.edu/resolve/api?umlaut.request_id=701544&amp;.....</refresh_url>    
    <refresh_url_path>/resolve/api?umlaut.request_id=701544&amp;.....</refresh_url_path>
    <requested_wait_seconds>4</requested_wait_seconds>
    <services_in_progress>       
          <service name="fulltext" />         
          <service name="holding" />         
          <service name="table_of_contents" />         
          <service name="highlighted_link" />         
          <service name="audio" />         
          <service name="holding_search" />        
    </services_in_progress>
  </in_progress>
```

This block will only be present when `<complete>` is `false`. 

`<refresh_url>` provides a url the client can request again to see further results. If the client user agent does not support cookies, then this refresh_url must be used to continue retrieving results from the same Umlaut request, instead of accidentally creating a new request. Even if your client does support cookies, using the `<refresh_url>` is safest--simply refreshing the URL you loaded initially may accidentally create a new request. (The refresh_url given includes an umlaut.request_id parameter to ensure connection to the proper request). **note well:** The URL, like any other data in XML, is XML-escaped, and needs to be un-escaped before using. 

`<requested_wait_seconds>`   is a request from Umlaut for the client to wait this many seconds before asking for more results.  Umlaut has no way to enforce this, it's only a request. Please wait a reasonable amount of time to avoid overloading Umlaut however. 

`<services_in_progress>`  lists the ServiceTypeValues that may still have responses coming, that may not be complete.  A list of all possible ServiceTypeValues in a default Umlaut installation can be found in the Umlaut code. 
