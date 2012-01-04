While Umlaut has a full XML/JSON [[Data API Response]], for the common use case of embedding Umlaut content on an external page, it's just too much work to use the full data api.  

This HTML Snippet API Response is meant for when you want Umlaut to generate the HTML, but you want to embed that HTML on an external page. The API will deliver sections of generated HTML, that you can include elsewhere. 

If you plan to include it via javascript, you will likely find it even more convenient and less work to use the Umlaut [[JQuery Content Utility]], saving you even more work. The Content Utility javascript helper uses the API behind the scenes. 