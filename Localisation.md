Localisation is currently only available as an [unstable branch](https://github.com/ronan-mch/umlaut/tree/localisation) on a ronan-mch's Umlaut fork. This page is a placeholder and contains some notes which may be useful if you want to experiment with it.

Localisation is accomplished through Rails' [I18n API](http://guides.rubyonrails.org/i18n.html). At present, translation files only exist for English and Danish. There are likely to be errors in the Danish translation file as it has been translated by a proficient but non-native speaker. 

Localisation is set by the `umlaut.locale` URL parameter rather than a session variable or cookie. This ensures that URLs can be shared between users without losing language data.

To enable localisation, set `localisation_enabled true` in umlaut_controller.rb. Remove the comments from `set_locale` and `default_url_options` in umlaut_controller.rb. 

In order to contribute a new translation, copy one of the existing files in config/locales and replace the text values with your own translation. Add the name of your language with its abbreviation to all the other language files so that it can be referenced properly by the locale selector (e.g. da: Dansk). 

Migration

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
