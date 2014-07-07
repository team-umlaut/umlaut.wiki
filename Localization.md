Umlaut (as of version 4.0) provides support for localization -- displaying in different languages -- via [Rails' standard i18n feature](http://guides.rubyonrails.org/i18n.html). Umlaut localization was originally contributed by @ronan-mch of the Royal Library of Denmark.  

Umlaut is an expansive and very extensible application; not all areas may as of yet been localized. If you discover an area or a particular service which is not yet localized but which you would like to be, please let us know. However, the Royal Library of Denmark is already using Danish-localized Umlaut, so it is sufficiently complete for at least some real use cases. 

## Providing new translations

At present, only Danish translation is built-into Umlaut; you can create additional translation files in your local app, or better yet contribute them back to Umlaut. In order to make a new translation, copy Umlaut's English translation file at https://github.com/team-umlaut/umlaut/blob/master/config/locales/en.yml to a new language abbreviation in your local app (eg `./config/locales/fr.yml`), and translate all values. 

A local translation file can also be used to change textual labels used in Umlaut even in English, overriding specified labels from Umlaut's distribution translation file. You can copy only parts of the original translation file, and override them locally, and the distribution values will be used for other keys you do not override. 

## umlaut.locale URL param specifies locale
The current locale is specified by the `umlaut.locale` URL parameter, for instance, in a URL: `/resolve?title=something&umlaut.locale=da`. 

If no locale is present in the URL, the setting of `I18n.default_locale` will be used. 

In the future, we might make locale-specifying URL's prettier, maybe something like `/en/resolve?title=`, *but this is not operative at present.* Let us know if it's important for your use case. 

## Enabling i18n localization

You don't need to do anything to turn on localization, it's already on, and will be activated if `umlaut.locale` is present as a query param. 

However, you may wish to set `I18n.default_locale` in your `config/application.rb` file. You may also wish to specify which locales your app allows and supports by setting eg `config.i18n.available_locales = [:en, :da]`. 

If you'd like a UI element for changing the locale to show up, add `show_localization_selector true` to your local `app/controllers/umlaut_controller.rb` config block. But you can also customize your Umlaut header to provide your own locale selection UI.  You can use Umlaut's default as a guide if you like. 

## Localization fallback feature

Standard Rails I18n provides a feature where you can specify 'fallbacks' -- if the Spanish locale is selected, but a translation is not available in Spanish, you might want to fallback to the English translation. 

Since Umlaut is so extensible and constantly changing, it might be hard for other translations to keep up with English, and if this is an acceptable fallback for your context it might be wise. In your `config/application.rb`, specify for instance:

     config.i18n.fallbacks =[:en]

## Special Cases in the Translation Files

There are some cases where the translation files are organized and used systematically to deal with Umlaut's flexibility and pluggability. 

### Display section names

The titles and optional prompts of sections of the Umlaut resolve menu screen are controlled by I18n translation files, in a way organized by the section's `div_id`.  To find out a section's div_id, you can look at the [source code](https://github.com/team-umlaut/umlaut/blob/master/app/controllers/umlaut_configurable.rb#L281) where default configuration for display sections is done. 

Or you can use a web browser's dev tools to look for the `id` attribute on the `div` wrapping a given umlaut_section (a bit messier HTML than it could be sorry):

~~~
<div id="excerpts">
     <div class="umlaut" style="">
          <div class="umlaut-section excerpts">
~~~

So for umlaut display section with div_id `excerpts`, the title and prompt are configured in the i18n translation file like:

~~~
en:
  umlaut:
    display_sections:
      excerpts:
         title: Limited Excerpts
         prompt: "A limited preview which may include table of contents, index, and other selected pages."
~~~

You can of course look at the existing Umlaut translation file to find a key you want to override here too. You can create a local file at `./config/locales/en.yml` and over-ride just certain keys in it. 

The `title` key actually may not be specified in the translation file, because as a default Umlaut will use the name of the ServiceTypeValue that is handled by the display section. 

### ServiceTypeValue names

Umlaut ServiceResponses are categorized into types, or as they are called in Umlaut (for unfortunate historical reasons) ServiceTypeValue's.  For instance, `fulltext`, `excerpts`, `document_delivery`,  `highlighted_links` ("see also" links) -- are all identifiers for ServiceTypeValues. 

Sometimes Umlaut needs to refer to responses of a certain type by name, when creating UI. For instance "Full text links" or "request services".  These names are also used as the default titles of a display section -- a display section that only displays `fulltext` will by default use the name of the `fulltext` ServiceTypeValue as it's title heading. 

These names are controlled in the i18n translation file too, under `umlaut.service_type_names`, and using standard Rails i18n pluralization functionality to specify a singular and plural name:

~~~
en:
  umlaut:
    service_type_names:
      fulltext:
        one: fulltext link
        other: fulltext links
      table_of_contents:
        one: table of contents
        other: tables of contents
~~~

### Services and their generated ServiceResponses

## Database Setup/Correction

(TODO: Provide Umlaut migration that does this?)

Using localisation may cause problems if your collation is not set to UTF8 in your MySQL database. The problem arises when using the locale selector dropdown; Rails will force UTF8 when sending a form, which will cause a collations error if the Umlaut database has not been created with a UTF8 collation (latin1_swedish_ci is the default). In order to update your collation you can run the following SQL statements, replacing umlaut_db with the name of your umlaut db:

    ALTER DATABASE umlaut_db CHARACTER SET utf8 COLLATE utf8_general_ci;
    ALTER TABLE `umlaut_db`.`clickthroughs`CONVERT TO CHARACTER SET utf8 COLLATE utf8_general_ci;
    ALTER TABLE `umlaut_db`.`dispatched_services` CONVERT TO CHARACTER SET utf8 COLLATE utf8_general_ci;
    ALTER TABLE `umlaut_db`.`permalinks` CONVERT TO CHARACTER SET utf8 COLLATE utf8_general_ci;
    ALTER TABLE `umlaut_db`.`referent_values` CONVERT TO CHARACTER SET utf8 COLLATE utf8_general_ci;
    ALTER TABLE `umlaut_db`.`referents` CONVERT TO CHARACTER SET utf8 COLLATE utf8_general_ci;
    ALTER TABLE `umlaut_db`.`requests` CONVERT TO CHARACTER SET utf8 COLLATE utf8_general_ci;
    ALTER TABLE `umlaut_db`.`schema_migrations` CONVERT TO CHARACTER SET utf8 COLLATE utf8_general_ci;
    ALTER TABLE `umlaut_db`.`service_responses` CONVERT TO CHARACTER SET utf8 COLLATE utf8_general_ci;
    ALTER TABLE `umlaut_db`.`sfx_urls` CONVERT TO CHARACTER SET utf8 COLLATE utf8_general_ci;
