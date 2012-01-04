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