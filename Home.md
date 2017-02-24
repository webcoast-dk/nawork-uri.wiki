# What is it?
nawork-uri is a modern, flexible extension for creating and managing urls and redirects in the TYPO3 CMS. The main features are:

* automatic creation of nice looking urls based on page paths, records, ...
* automatic page not found/not accessible handling
* backend modules for managing urls and redirects
* easy ways to extend url creation
* configuration per domain (can be disabled for a specific domain)


# How does it work?
In general nawork-uri works mostly like realurl or cooluri. From the technical point of view it is more like cooluri, as it was forked from that a long time ago. The urls are only available if there were created through the CMS's link process. nawork-uri uses several hooks provided by the CMS. The used hooks are listed in order of request execution.

## Determining the parameters from the url (checkAlternativeIdMethods-PostProc)
This is run in the process when the CMS is trying to determine the page to show. During the process the url is looked up in the database. If it is found, the page id, language and other parameters stored with the url are set for the request. If the url is not found the page not found handling is triggered.

## Checking for redirects (configArrayPostProc)
At this point the configuration is loaded and the frontend is nearly completely initialised. Here nawork-uri checks, if it should send a redirect to the browser. This is done in two cases:  
1. The requested url was an old url (created automatically after, e.g. a page was renamed) or a manually created redirect (known as short url). In this case nawork-uri sends a "Location" header to point the browser to the current url.  
2. The requested url is not a path url but a parameter url like "index.php?id=...". In this case nawork-uri tries to get the corresponding path url, or creates it if a valid BE user login is found, and redirects the user to the path url. This take also place when a user clicks the preview button in the backend.

## Creating links (linkData-PostProc)
When links are created via typolink, extbase's uri builder or any other TYPO3 way the url is processed by the linkData method. After the final creation of the url it is handed to registered functions/methods. At this point nawork-uri takes the generated parameter url and transforms it into a path url. This is the most complex part, as this is where the real magic happens. This process is also extendable through your own transformation services.

# How are the path urls created (transformation services)?
nawork-uri does not use a fixed set of transformations like cooluri, but uses a mechanism that is called "transformation services". Each parameter that is to be transformed (mentioned in the configuration file) has a type. This type is the registered type for a transformation service. This makes nawork-uri really flexible in how the path urls are created.

Each transformation service must at least have a corresponding transformation configuration. For simple configurations with only one settings level this is sufficient. If the configuration is more complex, like e.g. in the PagePath\TransformationService an additional configuration reader is necessary. All the classes (TransformationService, TransformationConfiguration and ConfigurationReader) must reside in the same namespace, e.g. \Vendor\MyExt\Transformation\ as the class names are automatically built based on the transformation service's class name.

See which [transformation services](Transformation-services) are provided by nawork-uri and what configuration options are available for them.

# Configuration
The configuration files are written in XML like with cooluri. The XML files are compiled into a php object and stored via the caching framework. The configuration files can inherit from each other. E.g. is there a default configuration that contains several useful settings like characters replacement for special german, french, cyrillic and more characters. Furthermore does it contain default settings for the page path. You can use the "extends" attribute in several places to get this configuration block from another registered configuration before applying the options from the current file. See [configuration examples] (Configuration-examples) how this is done.

How to make use of a configuration file has changed in version 3.0.0.

## Version 2.3 - 2.7
Use ConfigurationUtility::registerConfiguration($domain) where $domain is the host name you want to configuration to be active for. So, if you have, e.g. development, testing and live host names you need to register the configuration three times.
## Version 3.0 and above
Use ConfigurationUtility::registerConfiguration($identifier) where $identifier is a identifier the configuration is later shown in the configuration selection field in the domain records. You can use camel cased or underscored syntax for the identifier. The identifier is then converted to spaced format for the label. If the identifier does **not** start with a domain, e.g. www.work.de it is capitalised to provide the best possible readability.

To activate a configuration for a specific domain, you have to select it in the corresponding domain record. If a domain record does not have a configuration set but you point it via the "master domain record" field to another domain record, the referenced records configuration is used.

# Page found/page not accessible handling
nawork-uri supports page not found, as well as page not accessible handling. The page not found handling is called, after a user has requested a url that is not known to nawork-uri. The page not found handling can also be called when a non-existing page id/alias is requested. To use nawork-uri's page not found handling you need to set  

    $GLOBALS['TYPO3_CONF_VARS']['FE']['pageNotFound_handling'] = 'USER_FUNCTION:Nawork\\NaworkUri\\Controller\\Frontend\\UrlController->handlePageNotFound'

Having this set you can also use the page not accessible. This is called, after you have requested a page but you are missing the rights to see this page, because you need to be logged in. We recommend setting this because it catches all page not found cases that are thrown by the TYPO3 frontend itself, e.g. if an extension calls `$GLOBALS['TSFE']->pageNotFoundAndExit();`

Both cases (page not found and page not accessible) support 3 behaviors:  
1. Message: This simply outputs the configured string as html.  
2. Redirect: This redirects the user to the configured url.  
3. Page: The most common use case, where a configured url is fetched or a given page rendered and output.

The cases 1 and 3 use the configured http status, while case 2 uses a 301 status and is therefore not a real 404.

Read more about the page not found handling on the [dedicated wiki page](Page-not-found-handling).

# Contact & contribution
This wiki is not expected to be complete. If you are missing something, feel free to write us an email. Open up an issue if you think you have found a bug.

If like to contribute you are welcome to fork the repository and create a pull request.