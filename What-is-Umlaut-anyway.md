?

Umlaut is software for libraries (you know the kind with books), which deals with advertising services for specific known citations. It runs as Ruby on Rails application via an engine gem. 

Umlaut could be called an 'open source front-end for a link resolver', and that describes Umlaut's historical origin and one of it's prime use cases. But in using and further developing Umlaut, I've come to realize that it has a more general purpose, as a new kind of infrastructural component. 

Better, although a bit buzzword laden:

>  **Umlaut is a just-in-time aggregator of  "last mile" specific citation services, taking input as OpenURL, and providing an HTML UI as well as an api suite for embedding Umlaut services in other applications.**

(In truth, that's just a generalization of what your OpenURL Link Resolver does now, but considered from a different more flexible vantage). 

Let's take those clauses apart to get at what Umlaut is:

### Last Mile, Specific Citation

Umlaut is not concerned with the search/discovery part of user research. Umlaut's role begins when a particular item has been identified, with a citation in machine-accessible form (ie, title, author, journal, page number, etc., all in seperate elements). 

Umlaut's role is to provide the user with _services_ that apply to the item of interest. Services provided by the hosting institution, licensed by the hosting institution, or free services the hosting institution wishes to advertise/recommend to it's users. 

Umlaut strives to supply links that take the user in as few clicks as possible to the service listed, without ever listing 'blind links' that you first have to click on to find out whether they are available. Umlaut pre-checks things when neccesary to only list services, with any needed contextual info, such that the user knows what they get when they click on it. Save the time of the user. 

### Aggregator

One of the most important services for most environments is full text availability. Other services can include:

*  ILL 
* local document delivery
* location/availability information for physical copies in the library
* 'search inside' the item, even if no full text available
* Metadata about the item of interest ('cited by', similar items, abstract, cover image, etc)


Or anything else an Umlaut service plugin is written for. Umlaut provides a plugin architecture to make it easy to add additional sources of information. See [Writing a Service Plugin]. 

Umlaut has a somewhat sophisticated (and unfortunately sometimes complex under the hood) architecture allowing services to be executed concurrently in waves, to try to minimize user wait time even when consulting many external sources, and allow some results to be shown while other results are still coming in. 

### Just In Time

In the current library tech environment, in order to show all these services to a user, multiple sources of information likely need to be consulted. 

A prime source of information is of course your local link resolver knowledge base product. However, many of us have information relevant to specific item services which in the 'catalog' but not in the link resolver knowledge base. 

There are other sources of information which are not local at all -- for instance, finding out if there is a full text copy in Google Books, Internet Archive, or HathiTrust; or if there is a limited preview from Amazon.  You likely haven't loaded all this information about third party free resources in the local catalog (it's not entirely clear how to do so in a standard machine-accessible way), and you shouldn't need to in order to advertise them to users. 

Umlaut has no 'knowledge base' of it's own -- instead it calls out to other sources, using APIs, to determine service availability. Including local knowledge bases (catalog, link resolver), and third party remote knowledge bases (Amazon, Google, etc).  Umlaut gets this information 'just in time', 'on demand', as a request for a particular item of interest comes in. 

Any source that has a suitable API, an Umlaut service plug-in can be written for. 

### OpenURL input

Umlaut takes it's input (citations described in a machine-actionable way) as an [OpenURL](http://www.niso.org/standards/z39-88-2004), specifically an OpenURL using one of the 'traditional' scholarly item formats. (*:book, *:journal and *:dissertation from the [registered metadata formats](http://alcme.oclc.org/openurl/servlet/OAIHandler?verb=ListRecords&metadataPrefix=oai_dc&set=Core:Metadata+Formats))

OpenURL is not neccesarily a format I advocate. As a standard, I think it ended up over-abstracted and over-engineered and difficult to work with in 1.0. 

In part, Umlaut uses OpenURL because of it's legacy (and still important use case) as a front-end for an OpenURL link resolver knowledge base, it lessens impedence to use the same input schema for Umlaut as a link resolver it will talk to. 

But OpenURL also comes with a huge 'external' advantage -- the large installed base of platforms that support linking out to a local institutional OpenURL resolver...

### HTML Interface

Most libraries (at least academic), already have a whole bunch of third party sites generating OpenURL links pointing to a local institutional service. You can point all these to an Umlaut installation instead to **make Umlaut the 'front door' to your libraries services for items identified elsewhere.**

This is exactly what Umlaut is for. (You can change OpenURL base url configuration at every service, or just change your DNS so the already registered URL points at Umlaut now). 

A properly set up and localized Umlaut will serve just as well as the 'front door' for monographs as it does for journal articles, and you may wish to point additional configurable third party platforms at it that weren't previously pointed at your link resolver. (eg "ISBN" searches from LibX or WorldCat to Umlaut, etc.)

### APIs, Aggregation Again

Once you have Umlaut aggregating 'just in time' specific item services from multiple sources, one starts to realize that there are other interfaces where known items with machine-actionable descriptions exist, and you might want to embed these aggregated services there. 

Umlaut has a suite of API's to make this possible.  There exists an XML/JSON [API] that delivers everything in an Umlaut response in machine-actionable format. 

But what has proven more useful is instead Umlaut services which deliver _html snippets_, individual chunks of HTML representing sections in an Umlaut page.  These complete HTML sections can then be placed onto a web page of another application. 

There is an XML/JSON api for these html snippets. But generally, what you'll use is instead a [JQuery Content Utility] which will let you place Umlaut content on a page in very few lines of JQuery, with hooks to allow custom transformation and placement logic. All you need to add Umlaut content to another app's item detail page with the JQuery utility is:

* Ability to add javascript to that page
* Ability for Javascript to get or construct an OpenURL representing the item of interest
* Ability to use JQuery selectors or other javascript DOM logic to determine where on page to place each section. 

This shows how Umlaut is a key infrastructural component, that keeps you from having to implement the same things on multiple platforms.  With an Umlaut set up [consuming many services and delivering to multiple platforms](http://bibwild.files.wordpress.com/2010/09/presentation.pdf#page=8), adding a new service is something you do once in Umlaut, and it shows up on all platforms delivered to.  Delivering to a new platform is something you do once, and it'll get all future services you add automatically too.  Umlaut's role as a service aggregator really shines there. 

## Try it out

(To be done, a screencast. Interested in seeing it? Let me know). 

One easy way to see what Umlaut can do is to use [Google Scholar](http://scholar.google.com/), setting an Umlaut implementer institution as a "Library Links" [preference](http://scholar.google.com/scholar_preferences).  My own institution is "Johns Hopkins University" -- check that as a preference, now search for things on Google Scholar, and click on the "Find It @ JH" link to be redirected to Umlaut. Try it for both article and monograph hits. Look for the more subtle 'Find It @ JH' link in the row of links underneath a hit as well as as the prominent right-column link. 

## Why not just use SFX?


