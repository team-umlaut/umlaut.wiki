There are a variety of ways to customize Umlaut look-and-feel and behavior in your local app. 

In general, you should find the smallest, cleanest, most "surgical" way of specifying a desired customization. The less code you write, the less code you over-ride (or copy-and-paste or duplicate) from Umlaut, the better. This will make it more likely you'll be able to upgrade to future versions of Umlaut without problems, *and* it will minimize the amount of code you have to maintain locally in a local 'fork' of some part of umlaut's functionality. 

You should never edit code in Umlaut gem source for purely local use, there should always be a way to customize Umlaut behavior in your local app using the standard distro un-modified gem. If there's not, we should fix/refactor Umlaut so there is.  The only reason to edit Umlaut gem code is to write something to contribute back to Umlaut as a bug fix or new feature. Or to just generally experiment and see how Umlaut works. But we recommend running an app based on a locally modified version of Umlaut -- unless you really want to create a local fork. 

Here are some ways Umlaut can be customized by your local app. 

## Customize CSS

A large amount of look and feel changes can actually be done purely with custom CSS. 

For instance, to 

## Local Rails layout

## 'Section' configuration

## Write custom local service plugin

Writing a custom local service plugin should be pretty much the same process as writing an official Umlaut distro service plugin, the source will just live in your local app instead of in shared Umlaut distro codebase.  Unless you have a local service whose functionality is really quite unique to your environment, consider contributing it back to Umlaut. 

See [Writing a Service Plugin] (tbd)