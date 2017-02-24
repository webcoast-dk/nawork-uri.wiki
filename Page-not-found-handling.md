# Situations where page not found/accessible handling can occur

There are different situations where the page not found handling (meaning also not accessible) can occur.

The first and most simple case is, when a url is requested, that is not known to nawork-uri. This happens because nawork-uri stores all generated urls in the database. So, if a url is guessed, it might not exist. It can also occur, after a page is deleted, because the existence of the page behind the url is checked too. This is always available as long as nawork-uri is activated for the current domain.

The second case is, when a page id/alias is requested that does not exist. This is only available, if

    $GLOBALS['TYPO3_CONF_VARS']['FE']['pageNotFound_handling'] = 'USER_FUNCTION:Nawork\\NaworkUri\\Controller\\Frontend\\UrlController->handlePageNotFound'

is set. This sets nawork-uri as the page not found handler for the `TypoScriptFrontendController`. If anywhere in the frontend generation process `$GLOBALS['TSFE']->pageNotFoundAndExit();` gets called, it is nawork-uri's turn to handle it.

Another case is, when a login protected page is requested without a login. To have this handled by nawork-uri it is also necessary to have nawork-uri registered as the page not found handler for the frontend.

# Behaviours

If nawork-uri's page not found handling gets called, it decides if page not found or page not accessible is the case, based on the `pageAccessFailureReasons` provided by the caller.

If the caller is the `TypoScriptFrontendController` it provides the array key `fe_group` in the `pageAccessFailureReasons` in case of a login protected page. If there is a `PageNotAccessibleConfiguration` available in the currently loaded configuration object, this is used for handling the event as page not accessible. If those conditions are not met, but there is a `PageNotFoundConfiguration` available in the currently loaded configuration object, it is used to handle the event as page not found.

In both cases are there 3 types of behavior:

### Message
This simply outputs the configured `Value` as html to the browser. This uses the configured `Status` as the http status header value.

### Redirect
This sends a redirect to the url configured as `Value`. This always uses `HTTP/1.1 301 Moved Permanently` as the http status header value. Therefore this is not a real 404.

### Page
This is the most common use case and uses the configured `Status` as the http status header value. The detailed behaviour depends on, if we are handling a page not accessible or page not found event.

In case of a page not accessible situation the `Value` can be a page id or a value to create a new internal request to return the html of that page, or a url to get it fetched and its html returned. If the configured page is also protected by a login, there is a fallback to default "forbidden" message to avoid loops.

In case of a page not found situation the `Value` can also be a url, that is fetched and its html returned, or a page id or an alias. An alias is a good choice, because the rendered page can be changed by editors by moving the alias from one page to another. Having a page id/alias there is a difference between the caller being nawork-uri's `Frontend\UrlController` providing the key `nawork_uri` in the `pageAccessFailureReasons` or the the `TypoScriptFrontendController` providing nothing special in this case. If the caller is the `TypoScriptFrontendController` an internal request is created with the new page id, just like in the page not accessible handling. The rendering page's html is then output. In the other case the configured `Value` is set as the new page id in the `TypoScriptFrontendController`. Thereafter the default page rendering happens. This saves an additional requests. It is possible because this case happens early in the frontend process chain, while determining the page id to render.