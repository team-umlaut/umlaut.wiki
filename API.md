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

### request_id

```xml
<request_id>701544</request_id>
```

Umlaut's internal request id. API clients usually don't need this, but can be useful if you want a unique identifier for this OpenURL request. May also be useful if you want to call other Umlaut actions on this same OpenURL request, ensuring that Umlaut matches to the same request, by including `&umlaut.request_id` in your request.

### context_object_xml

Contains an OpenURL context object in XML serialization. May include enhanced citation metadata from Umlaut.

### complete

```xml
<complete value="true">true</complete>
```

When accessing Umlaut over an API, it's important to realize that the initial response from Umlaut may not include all Umlaut information. Umlaut continues to run services in the background that can generate responses and enhance metadata. `<complete>` will contain `true` or `false` depending on whether background services are still executing. Further elements in the response provide information on what is still executing, and how to retrieve further information. 



### in_progress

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


### service_statuses

```xml
<service_statuses>
  <service id="ElsevierCover">
    <class_name>ElsevierCover</class_name>
    <display_name>ElsevierCover</display_name>
    <created_at>2012-01-04 16:38:26 UTC</created_at>
    <status>successful</status>
    <exception_info></exception_info>
    <service_types_generated>
      <name>cover_image</name>
    </service_types_generated>
  </service>
</service_statuses>
```

This block provides information on the internal service plug-ins involved in this Umlaut request, and what their status is. In most cases, an API client will not need this information. 

`<status>` can be one of:
* in_progress : Currently executing
* queued : Background service which is queued up, but not yet running. 
* succesful : completed succesfully (may or may not have generated any responses)
* failed_fatal:  A fatal error condition was encountered, for instance a bug in Umlaut code. 
* failed_temporary: An error condition was encountered, but Umlaut ''may'' try to run the service again, the error was not fatal, for instance an external service timed out. 

These constants are defined in app/models/dispatched_service.rb

If the `<status>` is `failed_fatal` or `failed_temporary`, there may be error information in an <exception_info> block.

### <responses>

The meat, the actual response or 'target' data generated by Umlaut. These responses are grouped by ServiceTypeValues. A given ServiceTypeValue identifies a certain type of service, like full text, or library holdings. The list of possible ServiceTypeValues in a default Umlaut installation can be found in the relevant Umlaut distribution data file  service_type_values.yml.

The `<responses>` block contains 0 or more `<type_group>` blocks. Each type_group has a name attribute identifiying the ServiceTypeValue, also provides you with user-displayable label for this type, and tells you if all services that generate this type are complete or not. A type_group will only be present if it contains responses. 

```xml
<type_group name="abstract">
  <display_name>Abstract</display_name>
  <display_name_plural>Abstracts</display_name_plural>
  <complete>true</complete>

  [...]
</type>
```

### response

```xml
<response id="86">
  <service>EmailExport</service>
  <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See   documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
  <display_text>Email</display_text>
  <url/>
  <notes/>
  <link_supports_ajax_call>true</link_supports_ajax_call>
  <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/86</umlaut_passthrough_url>
</response>
```

Each type_group will have one or more `<response>` blocks in it. A `<response>` represents an individual piece of data generated by umlaut. This is what most clients will be most interested in, but it's tricky to deal with because the contents of a `<response>` are quite variable. They can vary between responses for different ServiceTypeValues, and there can even be specialized data only in responses belong to a particular Service plug-in.  All the data that Umlaut has is included here, including some really intended for internal use only. 

However, don't despair, there are a few things you can count on. The `<display_text>` element will always include the label or heading that is to be used for the response. A `<notes>` element may be present with additional explanatory text. These alone, plus a linking url, will be enough for many clients.  See [ServiceResponse](http://rubydoc.info/github/team-umlaut/umlaut/master/ServiceResponse) docs for keys used by convention.  

Standard internal metadata includes a <service> element which will contain the name of the service plug-in that generated this response. (Match to services listed in <service_statuses> above). 


### Linking url: `<umlaut_passthrough_url>`

You may see the `<url>` element in the response and be tempted to use it to send the user to this response. **You are strongly cautioned not to do so.**  In the Umlaut architecture, urls can be generated on-demand when the user clicks on an element, not at time of original response (this is because even generating the url is sometimes an expensive operation). This means that the `<url>` element is not guaranteed to be there, and when it is there is not guaranteed to be accurate. On top of all that, the application of a proxy pass through won't be applied yet to the url found here. 

You should instead use the `<umlaut_passthrough_url>` element. This will contain a URL pointing to your umlaut installation, of the form: `http://umlaut.university.edu/link_router/index/7447333`

When this URL is accessed, Umlaut will **redirect** the user to the actual destination--after calculating that destination, and applying any proxy or other filters, etc. In some cases it may end up redirecting to the same destination as `<url>`, but in other cases it may be somewhat different, or may work even if `<url>` was not present.

**Please use the umlaut_passthrough_url for linking.**

## Complete Example Responses

### In Progress: XML

```xml

<?xml version="1.0" encoding="UTF-8"?>
<umlaut>
  <request_id>6</request_id>
  <context_object_xml>
<ctx:context-objects xmlns:ctx='info:ofi/fmt:xml:xsd:ctx' xsi:schemaLocation='info:ofi/fmt:xml:xsd:ctx http://www.openurl.info/registry/docs/info:ofi/fmt:xml:xsd:ctx' xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'><ctx:context-object identifier='' timestamp='2012-01-04T11:58:24-05:00' version='Z39.88-2004'><ctx:referent><ctx:metadata-by-val><ctx:format>info:ofi/fmt:xml:xsd:journal</ctx:format><ctx:metadata><rft:journal xmlns:rft='info:ofi/fmt:xml:xsd:journal' xsi:schemaLocation='info:ofi/fmt:xml:xsd:journal http://www.openurl.info/registry/docs/info:ofi/fmt:xml:xsd:journal'><rft:isbn>1851960511</rft:isbn><rft:authors/></rft:journal></ctx:metadata></ctx:metadata-by-val></ctx:referent></ctx:context-object></ctx:context-objects>  </context_object_xml>
  <complete value="false">false</complete>
  <in_progress>
    <umlaut_request_id>6</umlaut_request_id>
    <refresh_url>http://blacklight.mse.jhu.edu:3000/resolve/api?format=xml&amp;isbn=1851960511&amp;umlaut.request_id=6</refresh_url>    
    <refresh_url_path>/resolve/api?format=xml&amp;isbn=1851960511&amp;umlaut.request_id=6</refresh_url_path>
    <refresh_url_partial_path>/resolve/api?format=xml&amp;isbn=1851960511&amp;skip_relative_url_root=true&amp;umlaut.request_id=6</refresh_url_partial_path>
    <requested_wait_seconds>4</requested_wait_seconds>
    <services_in_progress>
          <service name="cover_image" />  
          <service name="export_citation" />  
          <service name="fulltext" />  
          <service name="excerpts" />  
          <service name="highlighted_link" />  
          <service name="search_inside" />  
          <service name="audio" />  
    </services_in_progress>
  </in_progress>
  <service_statuses>
    <service id="ElsevierCover">
      <class_name>ElsevierCover</class_name>
      <display_name>ElsevierCover</display_name>
      <created_at>2012-01-04 16:58:24 UTC</created_at>
      <status>queued</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>cover_image</name>
      </service_types_generated>
    </service>
    <service id="EmailExport">
      <class_name>EmailExport</class_name>
      <display_name>EmailExport</display_name>
      <created_at>2012-01-04 16:58:24 UTC</created_at>
      <status>queued</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>export_citation</name>
      </service_types_generated>
    </service>
    <service id="HathiTrust">
      <class_name>HathiTrust</class_name>
      <display_name>HathiTrust</display_name>
      <created_at>2012-01-04 16:58:24 UTC</created_at>
      <status>queued</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>fulltext</name>
        <name>excerpts</name>
        <name>highlighted_link</name>
        <name>search_inside</name>
      </service_types_generated>
    </service>
    <service id="InternetArchive">
      <class_name>InternetArchive</class_name>
      <display_name>the Internet Archive</display_name>
      <created_at>2012-01-04 16:58:24 UTC</created_at>
      <status>queued</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>fulltext</name>
        <name>audio</name>
        <name>highlighted_link</name>
      </service_types_generated>
    </service>
    <service id="TxtHoldingExport">
      <class_name>TxtHoldingExport</class_name>
      <display_name>TxtHoldingExport</display_name>
      <created_at>2012-01-04 16:58:24 UTC</created_at>
      <status>queued</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>export_citation</name>
      </service_types_generated>
    </service>
    <service id="Ulrichs">
      <class_name>UlrichsLink</class_name>
      <display_name>Ulrich's Directory</display_name>
      <created_at>2012-01-04 16:58:24 UTC</created_at>
      <status>queued</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>highlighted_link</name>
      </service_types_generated>
    </service>
    <service id="UlrichsCover">
      <class_name>UlrichsCover</class_name>
      <display_name>UlrichsCover</display_name>
      <created_at>2012-01-04 16:58:24 UTC</created_at>
      <status>queued</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>cover_image</name>
      </service_types_generated>
    </service>
    <service id="Worldcat">
      <class_name>Worldcat</class_name>
      <display_name>OCLC Worldcat.org</display_name>
      <created_at>2012-01-04 16:58:24 UTC</created_at>
      <status>queued</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>highlighted_link</name>
      </service_types_generated>
    </service>
    <service id="WorldcatIdentities">
      <class_name>WorldcatIdentities</class_name>
      <display_name>WorldCat Identities</display_name>
      <created_at>2012-01-04 16:58:24 UTC</created_at>
      <status>queued</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>highlighted_link</name>
      </service_types_generated>
    </service>
  </service_statuses>
  <responses>
  </responses>
</umlaut>
```

### In Progress: JSON

### Complete: XML

```xml

<?xml version="1.0" encoding="UTF-8"?>
<umlaut>
  <request_id>1</request_id>
  <context_object_xml>
<ctx:context-objects xmlns:ctx='info:ofi/fmt:xml:xsd:ctx' xsi:schemaLocation='info:ofi/fmt:xml:xsd:ctx http://www.openurl.info/registry/docs/info:ofi/fmt:xml:xsd:ctx' xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'><ctx:context-object identifier='' timestamp='2012-01-04T12:04:50-05:00' version='Z39.88-2004'><ctx:referent><ctx:metadata-by-val><ctx:format>info:ofi/fmt:xml:xsd:book</ctx:format><ctx:metadata><rft:book xmlns:rft='info:ofi/fmt:xml:xsd:book' xsi:schemaLocation='info:ofi/fmt:xml:xsd:book http://www.openurl.info/registry/docs/info:ofi/fmt:xml:xsd:book'><rft:isbn>1851960511</rft:isbn><rft:btitle>Frankenstein </rft:btitle><rft:pub>Pickering &amp; Chatto Ltd</rft:pub><rft:tpages>200</rft:tpages><rft:title>Frankenstein: or the modern Prometheus : the 1818 text</rft:title><rft:authors><rft:au>Mary Wollstonecraft Shelley</rft:au></rft:authors></rft:book></ctx:metadata></ctx:metadata-by-val><ctx:identifier>urn:asin:1851960511</ctx:identifier></ctx:referent></ctx:context-object></ctx:context-objects>  </context_object_xml>
  <complete value="true">true</complete>
  <service_statuses>
    <service id="Amazon">
      <class_name>Amazon</class_name>
      <display_name>Amazon.com</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>abstract</name>
        <name>referent_enhance</name>
        <name>cover_image</name>
      </service_types_generated>
    </service>
    <service id="Amazon_bg">
      <class_name>Amazon</class_name>
      <display_name>Amazon.com</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>highlighted_link</name>
        <name>search_inside</name>
        <name>excerpts</name>
      </service_types_generated>
    </service>
    <service id="Blacklight">
      <class_name>Blacklight</class_name>
      <display_name>Blacklight JH Libraries Catalog</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>fulltext</name>
        <name>holding</name>
        <name>table_of_contents</name>
        <name>relevant_link</name>
      </service_types_generated>
    </service>
    <service id="CoverThing">
      <class_name>CoverThing</class_name>
      <display_name>LibraryThing</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>cover_image</name>
      </service_types_generated>
    </service>
    <service id="ElsevierCover">
      <class_name>ElsevierCover</class_name>
      <display_name>ElsevierCover</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>cover_image</name>
      </service_types_generated>
    </service>
    <service id="EmailExport">
      <class_name>EmailExport</class_name>
      <display_name>EmailExport</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>export_citation</name>
      </service_types_generated>
    </service>
    <service id="GoogleBookSearch">
      <class_name>GoogleBookSearch</class_name>
      <display_name>Google Books</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>fulltext</name>
        <name>cover_image</name>
        <name>highlighted_link</name>
        <name>search_inside</name>
        <name>excerpts</name>
        <name>referent_enhance</name>
      </service_types_generated>
    </service>
    <service id="Gpo">
      <class_name>Gpo</class_name>
      <display_name>U.S. Government Printing Office</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>highlighted_link</name>
        <name>fulltext</name>
      </service_types_generated>
    </service>
    <service id="HathiTrust">
      <class_name>HathiTrust</class_name>
      <display_name>HathiTrust</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>fulltext</name>
        <name>excerpts</name>
        <name>highlighted_link</name>
        <name>search_inside</name>
      </service_types_generated>
    </service>
    <service id="InternetArchive">
      <class_name>InternetArchive</class_name>
      <display_name>the Internet Archive</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>fulltext</name>
        <name>audio</name>
        <name>highlighted_link</name>
      </service_types_generated>
    </service>
    <service id="IsbnDb">
      <class_name>IsbnDb</class_name>
      <display_name>isbndb.com</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>highlighted_link</name>
      </service_types_generated>
    </service>
    <service id="IsiCitations">
      <class_name>Isi</class_name>
      <display_name>Web of Knowledge®</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>cited_by</name>
      </service_types_generated>
    </service>
    <service id="Jcr">
      <class_name>Jcr</class_name>
      <display_name>Journal Citation Reports®</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>highlighted_link</name>
      </service_types_generated>
    </service>
    <service id="JH_SFX">
      <class_name>Sfx</class_name>
      <display_name>Find It @ JH</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>fulltext</name>
        <name>document_delivery</name>
        <name>highlighted_link</name>
        <name>help</name>
      </service_types_generated>
    </service>
    <service id="Pubmed">
      <class_name>Pubmed</class_name>
      <display_name>PubMed</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>referent_enhance</name>
      </service_types_generated>
    </service>
    <service id="ScopusCitations">
      <class_name>Scopus</class_name>
      <display_name>Scopus</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>abstract</name>
        <name>cited_by</name>
        <name>abstract</name>
        <name>similar</name>
        <name>similar</name>
      </service_types_generated>
    </service>
    <service id="TxtHoldingExport">
      <class_name>TxtHoldingExport</class_name>
      <display_name>TxtHoldingExport</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>export_citation</name>
      </service_types_generated>
    </service>
    <service id="Ulrichs">
      <class_name>UlrichsLink</class_name>
      <display_name>Ulrich's Directory</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>highlighted_link</name>
      </service_types_generated>
    </service>
    <service id="UlrichsCover">
      <class_name>UlrichsCover</class_name>
      <display_name>UlrichsCover</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>cover_image</name>
      </service_types_generated>
    </service>
    <service id="Worldcat">
      <class_name>Worldcat</class_name>
      <display_name>OCLC Worldcat.org</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>highlighted_link</name>
      </service_types_generated>
    </service>
    <service id="WorldcatIdentities">
      <class_name>WorldcatIdentities</class_name>
      <display_name>WorldCat Identities</display_name>
      <created_at>2012-01-04 17:04:11 UTC</created_at>
      <status>successful</status>
      <exception_info>
      </exception_info>
      <service_types_generated>
        <name>highlighted_link</name>
      </service_types_generated>
    </service>
  </service_statuses>
  <responses>
    <type_group name="abstract">
      <display_name>Abstract</display_name>
      <display_name_plural>Abstracts</display_name_plural>
      <complete>true</complete>
      <response id="1">
        <service>Amazon</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Description from Amazon.com</display_text>
        <url>http://www.amazon.com/Frankenstein-Pickering-Classics-Wollstonecraft-Shelley/dp/1851960511%3FSubscriptionId%3D1S1R4KE79F07X8AS0JG2%26tag%3Djohnhopklibr-20%26linkCode%3Dxm2%26camp%3D2025%26creative%3D165953%26creativeASIN%3D1851960511</url>
        <notes></notes>
        <key>
abstract        </key>
        <content>
Since its publication in 1818, "Frankenstein" has become one of the most famous 19th-century novels, inspiring countless imitators, devotees and critics. In "Frankenstein" - the story of an ambitious young scientist and the monster he unleashes - Mary Shelley (1797-1851) questions the mystery of nature and the "principle of life". She provides a moral comment on the industrial age. Mary Shelley's most famous work synthesizes the prevailing philosophic attitudes of her day.        </content>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/1</umlaut_passthrough_url>
      </response>
    </type_group>
    <type_group name="document_delivery">
      <display_name>Request Service</display_name>
      <display_name_plural>Request Services</display_name_plural>
      <complete>true</complete>
      <response id="2">
        <service>JH_SFX</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>APL Borrowers</display_text>
        <url>http://aplill.jhu.edu/illiad.dll/OpenURL?sid=DEFAULT%20(Via%20SFX)&amp;isbn=1-85196-051-1&amp;version=2007-02-14-1233&amp;genre=book</url>
        <notes></notes>
        <authentication>
        </authentication>
        <source>
SFX/        </source>
        <sfx_base_url>
http://sfx.library.jhu.edu:8000/sfxlcl41        </sfx_base_url>
        <sfx_obj_index>
1        </sfx_obj_index>
        <sfx_target_index>
3        </sfx_target_index>
        <sfx_request_id>
12026618        </sfx_request_id>
        <sfx_target_service_id>
13700000000000015        </sfx_target_service_id>
        <sfx_target_name>
DOCDEL_ILLIAD_APL_LCL        </sfx_target_name>
        <citation_volume>
        </citation_volume>
        <citation_issue>
        </citation_issue>
        <citation_spage>
        </citation_spage>
        <debug_info>
 Target: DOCDEL_ILLIAD_APL_LCL ; SFX object ID:         </debug_info>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/2</umlaut_passthrough_url>
      </response>
      <response id="3">
        <service>JH_SFX</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>MSE Borrowers</display_text>
        <url>http://weldoc.welch.jhmi.edu/msel/illiad.dll/OpenURL?sid=DEFAULT%20(Via%20SFX)&amp;isbn=1-85196-051-1&amp;version=2007-02-14-1233&amp;genre=book</url>
        <notes></notes>
        <authentication>
        </authentication>
        <source>
SFX/        </source>
        <sfx_base_url>
http://sfx.library.jhu.edu:8000/sfxlcl41        </sfx_base_url>
        <sfx_obj_index>
1        </sfx_obj_index>
        <sfx_target_index>
4        </sfx_target_index>
        <sfx_request_id>
12026618        </sfx_request_id>
        <sfx_target_service_id>
13700000000000010        </sfx_target_service_id>
        <sfx_target_name>
DOCDEL_ILLIAD_MSE_LCL        </sfx_target_name>
        <citation_volume>
        </citation_volume>
        <citation_issue>
        </citation_issue>
        <citation_spage>
        </citation_spage>
        <debug_info>
 Target: DOCDEL_ILLIAD_MSE_LCL ; SFX object ID:         </debug_info>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/3</umlaut_passthrough_url>
      </response>
      <response id="4">
        <service>JH_SFX</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Peabody Institute Borrowers</display_text>
        <url>http://aflill.peabody.jhu.edu/illiad.dll/OpenURL?sid=DEFAULT%20(Via%20SFX)&amp;isbn=1-85196-051-1&amp;version=2007-02-14-1233&amp;genre=book</url>
        <notes></notes>
        <authentication>
        </authentication>
        <source>
SFX/        </source>
        <sfx_base_url>
http://sfx.library.jhu.edu:8000/sfxlcl41        </sfx_base_url>
        <sfx_obj_index>
1        </sfx_obj_index>
        <sfx_target_index>
5        </sfx_target_index>
        <sfx_request_id>
12026618        </sfx_request_id>
        <sfx_target_service_id>
13700000000000013        </sfx_target_service_id>
        <sfx_target_name>
DOCDEL_ILLIAD_PEABODY_AFL_LCL        </sfx_target_name>
        <citation_volume>
        </citation_volume>
        <citation_issue>
        </citation_issue>
        <citation_spage>
        </citation_spage>
        <debug_info>
 Target: DOCDEL_ILLIAD_PEABODY_AFL_LCL ; SFX object ID:         </debug_info>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/4</umlaut_passthrough_url>
      </response>
      <response id="5">
        <service>JH_SFX</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>SAIS Borrowers</display_text>
        <url>http://saisill.jhu.edu/illiad.dll/OpenURL?sid=DEFAULT%20(Via%20SFX)&amp;isbn=1-85196-051-1&amp;version=2007-02-14-1233&amp;genre=book</url>
        <notes></notes>
        <authentication>
        </authentication>
        <source>
SFX/        </source>
        <sfx_base_url>
http://sfx.library.jhu.edu:8000/sfxlcl41        </sfx_base_url>
        <sfx_obj_index>
1        </sfx_obj_index>
        <sfx_target_index>
6        </sfx_target_index>
        <sfx_request_id>
12026618        </sfx_request_id>
        <sfx_target_service_id>
111027614344001        </sfx_target_service_id>
        <sfx_target_name>
DOCDEL_ILLIAD        </sfx_target_name>
        <citation_volume>
        </citation_volume>
        <citation_issue>
        </citation_issue>
        <citation_spage>
        </citation_spage>
        <debug_info>
 Target: DOCDEL_ILLIAD ; SFX object ID:         </debug_info>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/5</umlaut_passthrough_url>
      </response>
      <response id="6">
        <service>JH_SFX</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>WelDoc</display_text>
        <url>http://weldoc.welch.jhmi.edu/weldoc/illiad.dll/OpenURL?sid=DEFAULT%20(Via%20SFX)&amp;isbn=1-85196-051-1&amp;version=2007-02-14-1233&amp;genre=book</url>
        <notes></notes>
        <authentication>
        </authentication>
        <source>
SFX/        </source>
        <sfx_base_url>
http://sfx.library.jhu.edu:8000/sfxlcl41        </sfx_base_url>
        <sfx_obj_index>
1        </sfx_obj_index>
        <sfx_target_index>
7        </sfx_target_index>
        <sfx_request_id>
12026618        </sfx_request_id>
        <sfx_target_service_id>
13700000000000000        </sfx_target_service_id>
        <sfx_target_name>
DOCDEL_ILLIAD_WELCH_LCL        </sfx_target_name>
        <citation_volume>
        </citation_volume>
        <citation_issue>
        </citation_issue>
        <citation_spage>
        </citation_spage>
        <debug_info>
 Target: DOCDEL_ILLIAD_WELCH_LCL ; SFX object ID:         </debug_info>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/6</umlaut_passthrough_url>
      </response>
    </type_group>
    <type_group name="help">
      <display_name>Help Link</display_name>
      <display_name_plural>Help Links</display_name_plural>
      <complete>true</complete>
      <response id="7">
        <service>JH_SFX</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>APL Librarian</display_text>
        <url>http://sfx.library.jhu.edu:8000/sfxlcl41/cgi/public/feedback.cgi?isbn=1-85196-051-1&amp;em=LibraryRequests%40jhuapl.edu&amp;sid=DEFAULT&amp;</url>
        <notes></notes>
        <authentication>
        </authentication>
        <source>
SFX/        </source>
        <sfx_base_url>
http://sfx.library.jhu.edu:8000/sfxlcl41        </sfx_base_url>
        <sfx_obj_index>
1        </sfx_obj_index>
        <sfx_target_index>
8        </sfx_target_index>
        <sfx_request_id>
12026618        </sfx_request_id>
        <sfx_target_service_id>
13700000000000007        </sfx_target_service_id>
        <sfx_target_name>
LOCAL_FEEDBACK_APL_LCL        </sfx_target_name>
        <citation_volume>
        </citation_volume>
        <citation_issue>
        </citation_issue>
        <citation_spage>
        </citation_spage>
        <debug_info>
 Target: LOCAL_FEEDBACK_APL_LCL ; SFX object ID:         </debug_info>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/7</umlaut_passthrough_url>
      </response>
      <response id="8">
        <service>JH_SFX</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>MSE Librarian</display_text>
        <url>http://sfx.library.jhu.edu:8000/sfxlcl41/cgi/public/feedback.cgi?isbn=1-85196-051-1&amp;em=asklib%40jhu.edu&amp;sid=DEFAULT&amp;</url>
        <notes></notes>
        <authentication>
        </authentication>
        <source>
SFX/        </source>
        <sfx_base_url>
http://sfx.library.jhu.edu:8000/sfxlcl41        </sfx_base_url>
        <sfx_obj_index>
1        </sfx_obj_index>
        <sfx_target_index>
9        </sfx_target_index>
        <sfx_request_id>
12026618        </sfx_request_id>
        <sfx_target_service_id>
13700000000000005        </sfx_target_service_id>
        <sfx_target_name>
LOCAL_FEEDBACK_MSE_LCL        </sfx_target_name>
        <citation_volume>
        </citation_volume>
        <citation_issue>
        </citation_issue>
        <citation_spage>
        </citation_spage>
        <debug_info>
 Target: LOCAL_FEEDBACK_MSE_LCL ; SFX object ID:         </debug_info>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/8</umlaut_passthrough_url>
      </response>
      <response id="9">
        <service>JH_SFX</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>SAIS Librarian</display_text>
        <url>http://sfx.library.jhu.edu:8000/sfxlcl41/cgi/public/feedback.cgi?isbn=1-85196-051-1&amp;em=saislibrary%40jhu.edu&amp;sid=DEFAULT&amp;</url>
        <notes></notes>
        <authentication>
        </authentication>
        <source>
SFX/        </source>
        <sfx_base_url>
http://sfx.library.jhu.edu:8000/sfxlcl41        </sfx_base_url>
        <sfx_obj_index>
1        </sfx_obj_index>
        <sfx_target_index>
10        </sfx_target_index>
        <sfx_request_id>
12026618        </sfx_request_id>
        <sfx_target_service_id>
13700000000000008        </sfx_target_service_id>
        <sfx_target_name>
LOCAL_FEEDBACK_SAIS_LCL        </sfx_target_name>
        <citation_volume>
        </citation_volume>
        <citation_issue>
        </citation_issue>
        <citation_spage>
        </citation_spage>
        <debug_info>
 Target: LOCAL_FEEDBACK_SAIS_LCL ; SFX object ID:         </debug_info>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/9</umlaut_passthrough_url>
      </response>
      <response id="10">
        <service>JH_SFX</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Welch Librarian</display_text>
        <url>http://www.welch.jhu.edu/ask/ask.cfm</url>
        <notes></notes>
        <authentication>
        </authentication>
        <source>
SFX/        </source>
        <sfx_base_url>
http://sfx.library.jhu.edu:8000/sfxlcl41        </sfx_base_url>
        <sfx_obj_index>
1        </sfx_obj_index>
        <sfx_target_index>
11        </sfx_target_index>
        <sfx_request_id>
12026618        </sfx_request_id>
        <sfx_target_service_id>
13700000000000009        </sfx_target_service_id>
        <sfx_target_name>
LOCAL_FEEDBACK_WELCH_LCL        </sfx_target_name>
        <citation_volume>
        </citation_volume>
        <citation_issue>
        </citation_issue>
        <citation_spage>
        </citation_spage>
        <debug_info>
 Target: LOCAL_FEEDBACK_WELCH_LCL ; SFX object ID:         </debug_info>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/10</umlaut_passthrough_url>
      </response>
    </type_group>
    <type_group name="highlighted_link">
      <display_name>See Also Link</display_name>
      <display_name_plural>See Also Links</display_name_plural>
      <complete>true</complete>
      <response id="11">
        <service>IsbnDb</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Compare online prices</display_text>
        <url>http://isbndb.com/d/book/frankenstein_b63/prices.html</url>
        <notes></notes>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/11</umlaut_passthrough_url>
      </response>
      <response id="12">
        <service>GoogleBookSearch</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Book Information</display_text>
        <url>http://books.google.com/books?id=BfSVQgAACAAJ&amp;as_pt=BOOKS&amp;ie=ISO-8859-1&amp;source=gbs_api</url>
        <notes></notes>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/12</umlaut_passthrough_url>
      </response>
      <response id="13">
        <service>InternetArchive</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>10 digital text files</display_text>
        <url>http://www.archive.org/search.php?query=title:%22frankenstein%22+AND+creator:%28mary+wollstonecraft+shelley%29+AND+(mediatype:texts)</url>
        <notes></notes>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/13</umlaut_passthrough_url>
      </response>
      <response id="15">
        <service>InternetArchive</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>1 digital audio file</display_text>
        <url>http://www.archive.org/search.php?query=title:%22frankenstein%22+AND+creator:%28mary+wollstonecraft+shelley%29+AND+(mediatype:audio)</url>
        <notes></notes>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/15</umlaut_passthrough_url>
      </response>
      <response id="26">
        <service>Worldcat</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Find in other libraries</display_text>
        <url>http://www.worldcat.org/isbn/1851960511</url>
        <notes></notes>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/26</umlaut_passthrough_url>
      </response>
      <response id="27">
        <service>WorldcatIdentities</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>About Shelley, Mary Wollstonecraft 1797-1851</display_text>
        <url>http://worldcat.org/identities/lccn-n79-61063</url>
        <notes>1,379 works in 4,470 publications with 130,187 total holdings in WorldCat</notes>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/27</umlaut_passthrough_url>
      </response>
      <response id="28">
        <service>WorldcatIdentities</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>About Mary Shelley</display_text>
        <url>http://en.wikipedia.org/wiki/Special:Search?search=Mary_Shelley</url>
        <notes></notes>
        <source>
Wikipedia        </source>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/28</umlaut_passthrough_url>
      </response>
      <response id="29">
        <service>WorldcatIdentities</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Frankenstein</display_text>
        <url>/resolve?url_ver=Z39.88-2004&amp;url_ctx_fmt=info%3Aofi%2Ffmt%3Akev%3Amtx%3Actx&amp;ctx_ver=Z39.88-2004&amp;ctx_tim=2012-01-04T12%3A04%3A16-05%3A00&amp;ctx_id=&amp;ctx_enc=info%3Aofi%2Fenc%3AUTF-8&amp;rft.title=Frankenstein&amp;rft_val_fmt=info%3Aofi%2Ffmt%3Akev%3Amtx%3Abook&amp;rft_id=info%3Aoclcnum%2F57185366</url>
        <notes>This author's most widely held work.</notes>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/29</umlaut_passthrough_url>
      </response>
    </type_group>
    <type_group name="fulltext">
      <display_name>Electronic Version</display_name>
      <display_name_plural>Electronic Versions</display_name_plural>
      <complete>true</complete>
      <response id="14">
        <service>InternetArchive</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>the Internet Archive: Project Gutenberg</display_text>
        <url>http://archive.org/details/frank10a</url>
        <notes></notes>
        <match_reliability>
unsure        </match_reliability>
        <edition_str>
Frankenstein        </edition_str>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/14</umlaut_passthrough_url>
      </response>
    </type_group>
    <type_group name="holding">
      <display_name>Copy in Library</display_name>
      <display_name_plural>Copies in Library</display_name_plural>
      <complete>true</complete>
      <response id="16">
        <service>Blacklight</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Milton S. Eisenhower Library Eisenhower Stacks PO 5397 .F54 1993a c. 1</display_text>
        <url>https://catalyst.library.jhu.edu/catalog/bib_1309053</url>
        <notes></notes>
        <call_number>
PO 5397 .F54 1993a        </call_number>
        <status>
Available        </status>
        <location>
Milton S. Eisenhower Library        </location>
        <collection_str>
Eisenhower Stacks        </collection_str>
        <source_name>
Eisenhower Stacks        </source_name>
        <copy_str>
c. 1        </copy_str>
        <coverage_str_array>
<records type="array"/>
        </coverage_str_array>
        <coverage_str>
        </coverage_str>
        <request_url>
https://catalyst.library.jhu.edu/catalog/bib_1309053/item/2390373/request        </request_url>
        <match_reliability>
exact        </match_reliability>
        <edition_str>
        </edition_str>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/16</umlaut_passthrough_url>
      </response>
      <response id="19">
        <service>Blacklight</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Institute of the History of Medicine Institute of the History of Medicine Books - Stack Level 8, Welch Library PR5397 .F7 1983 c. 1</display_text>
        <url>https://catalyst.library.jhu.edu/catalog/bib_136249</url>
        <notes></notes>
        <call_number>
PR5397 .F7 1983        </call_number>
        <status>
Available        </status>
        <location>
Institute of the History of Medicine        </location>
        <collection_str>
Institute of the History of Medicine Books - Stack Level 8, Welch Library        </collection_str>
        <source_name>
Institute of the History of Medicine Books - Stack Level 8, Welch Library        </source_name>
        <copy_str>
c. 1        </copy_str>
        <coverage_str_array>
<records type="array"/>
        </coverage_str_array>
        <coverage_str>
        </coverage_str>
        <request_url>
https://catalyst.library.jhu.edu/catalog/bib_136249/item/258407/request        </request_url>
        <match_reliability>
unsure        </match_reliability>
        <edition_str>
New American Library, 1983, 1963.        </edition_str>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/19</umlaut_passthrough_url>
      </response>
      <response id="20">
        <service>Blacklight</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Milton S. Eisenhower Library Eisenhower Stacks PO5397 .F54 1980 c. 1</display_text>
        <url>https://catalyst.library.jhu.edu/catalog/bib_425410</url>
        <notes></notes>
        <call_number>
PO5397 .F54 1980        </call_number>
        <status>
Available        </status>
        <location>
Milton S. Eisenhower Library        </location>
        <collection_str>
Eisenhower Stacks        </collection_str>
        <source_name>
Eisenhower Stacks        </source_name>
        <copy_str>
c. 1        </copy_str>
        <coverage_str_array>
<records type="array"/>
        </coverage_str_array>
        <coverage_str>
        </coverage_str>
        <request_url>
https://catalyst.library.jhu.edu/catalog/bib_425410/item/1310629/request        </request_url>
        <match_reliability>
unsure        </match_reliability>
        <edition_str>
Oxford University Press, 1980.        </edition_str>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/20</umlaut_passthrough_url>
      </response>
      <response id="21">
        <service>Blacklight</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Libraries Service Center Eisenhower AV Center Compact Disc 335 c. 1</display_text>
        <url>https://catalyst.library.jhu.edu/catalog/bib_2666097</url>
        <notes></notes>
        <call_number>
Compact Disc 335        </call_number>
        <status>
Available        </status>
        <location>
Libraries Service Center        </location>
        <collection_str>
Eisenhower AV Center        </collection_str>
        <source_name>
Eisenhower AV Center        </source_name>
        <copy_str>
c. 1        </copy_str>
        <coverage_str_array>
<records type="array"/>
        </coverage_str_array>
        <coverage_str>
        </coverage_str>
        <request_url>
https://catalyst.library.jhu.edu/catalog/bib_2666097/item/4570577/request        </request_url>
        <match_reliability>
unsure        </match_reliability>
        <edition_str>
(Sound Recording) Clever Factory,  c2006.        </edition_str>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/21</umlaut_passthrough_url>
      </response>
      <response id="22">
        <service>Blacklight</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Libraries Service Center Libraries Service Center PR5397.F7 1981 c. 1</display_text>
        <url>https://catalyst.library.jhu.edu/catalog/bib_2672012</url>
        <notes></notes>
        <call_number>
PR5397.F7 1981        </call_number>
        <status>
Available        </status>
        <location>
Libraries Service Center        </location>
        <collection_str>
Libraries Service Center        </collection_str>
        <source_name>
Libraries Service Center        </source_name>
        <copy_str>
c. 1        </copy_str>
        <coverage_str_array>
<records type="array"/>
        </coverage_str_array>
        <coverage_str>
        </coverage_str>
        <request_url>
https://catalyst.library.jhu.edu/catalog/bib_2672012/item/4583652/request        </request_url>
        <match_reliability>
unsure        </match_reliability>
        <edition_str>
Bantam, 1981.        </edition_str>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/22</umlaut_passthrough_url>
      </response>
      <response id="23">
        <service>Blacklight</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Milton S. Eisenhower Library Eisenhower - Request &amp; Use in Special Collections  </display_text>
        <url>https://catalyst.library.jhu.edu/catalog/bib_3668542</url>
        <notes></notes>
        <call_number>
        </call_number>
        <status>
Newly Acquired        </status>
        <location>
Milton S. Eisenhower Library        </location>
        <collection_str>
Eisenhower - Request &amp; Use in Special Collections        </collection_str>
        <source_name>
Eisenhower - Request &amp; Use in Special Collections        </source_name>
        <copy_str>
        </copy_str>
        <coverage_str_array>
<records type="array"/>
        </coverage_str_array>
        <coverage_str>
        </coverage_str>
        <request_url>
https://catalyst.library.jhu.edu/catalog/bib_3668542/item/5663538/request        </request_url>
        <match_reliability>
unsure        </match_reliability>
        <edition_str>
Grosset &amp; Dunlap, [1931?]        </edition_str>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/23</umlaut_passthrough_url>
      </response>
    </type_group>
    <type_group name="search_inside">
      <display_name>Search Inside Tool</display_name>
      <display_name_plural>Search Inside Tools</display_name_plural>
      <complete>true</complete>
      <response id="17">
        <service>Amazon_bg</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Amazon.com</display_text>
        <url>http://www.amazon.com/gp/reader/1851960511</url>
        <notes></notes>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/17</umlaut_passthrough_url>
      </response>
    </type_group>
    <type_group name="excerpts">
      <display_name>Limited Excerpts</display_name>
      <display_name_plural>Limited Excerpts</display_name_plural>
      <complete>true</complete>
      <response id="18">
        <service>Amazon_bg</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Amazon.com</display_text>
        <url>http://www.amazon.com/gp/reader/1851960511</url>
        <notes></notes>
        <asin>
1851960511        </asin>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/18</umlaut_passthrough_url>
      </response>
    </type_group>
    <type_group name="export_citation">
      <display_name>Export tool</display_name>
      <display_name_plural>Export tools</display_name_plural>
      <complete>true</complete>
      <response id="24">
        <service>TxtHoldingExport</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Send to phone</display_text>
        <url></url>
        <notes></notes>
        <link_supports_ajax_call>
true        </link_supports_ajax_call>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/24</umlaut_passthrough_url>
      </response>
      <response id="25">
        <service>EmailExport</service>
        <!-- Attributes really vary depending on particular service, this makes it kind of tricky to deal with in an API. See documentation in ServiceResponse for conventions. Reccommend that you use umlaut_passthrough_url for url. Final destination url isis calculated on-demand by umlaut. -->
        <display_text>Email</display_text>
        <url></url>
        <notes></notes>
        <link_supports_ajax_call>
true        </link_supports_ajax_call>
        <umlaut_passthrough_url>http://blacklight.mse.jhu.edu:3000/link_router/index/25</umlaut_passthrough_url>
      </response>
    </type_group>
  </responses>
</umlaut>
```

### Complete: JSON





