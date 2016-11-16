# Transformation services provided by nawork-uri
nawork-uri provides a basic set of transformation services that is sufficient for most of the sites we built and you will probably build.

## Database (record lookup)
This is probably the most complex transformation service. It is used to get a record from the database and fetch certain fields to the path from them. You can only select from one table and can compare the parameters value against one field in that table. Additional constraints with "WHERE" are **not** supported. This can be, e.g. used to transform a news id into the news' title. If the current language (language uid given for the link) is not "0", the transformation service tries to translate the record.

The available properties are:
* Table: The table name where to fetch the record form
* Patterns: An list of "Pattern" tags with at least one entry
* CompareField: The field to compare the parameters value to. Defaults to "uid".

### Configuration examples:
#### Most basic configuration
```xml
<TransformationConfiguration>
    <Name>tx_news_pi1[news]</Name>
    <Type>Database</Type>
    <Table>tx_news_domain_model_news</Table>
    <Patterns>
        <Pattern>{title}</Pattern>
    </Pattern>
</TransformationConfiguration>
```
#### Use title and uid in the pattern
```xml
<TransformationConfiguration>
    <Name>tx_news_pi1[news]</Name>
    <Type>Database</Type>
    <Table>tx_news_domain_model_news</Table>
    <Patterns>
        <Pattern>{title}-{uid}</Pattern>
    </Pattern>
</TransformationConfiguration>
```

#### Use different prefixes, depending on the language
```xml
<TransformationConfiguration>
    <Name>tx_news_pi1[news]</Name>
    <Type>Database</Type>
    <Table>tx_news_domain_model_news</Table>
    <Patterns>
        <Pattern>news-{title}</Pattern>
        <Pattern Language="1">nachricht-{title}</Pattern>
    </Pattern>
</TransformationConfiguration>
```

#### Use different compare field
```xml
<TransformationConfiguration>
    <Name>tx_myext_pi1[parameter]</Name>
    <Type>Database</Type>
    <Table>tx_myext_domain_model_record</Table>
    <CompareField>internal_id</CompareField>
    <Patterns>
        <Pattern>{title}</Pattern>
    </Pattern>
</TransformationConfiguration>
```

## Hidden ("removes" parameters)
This is the most simple transformation service. It always returns an empty string. This leads to the parameter not showing in the path. This is, e.g. used for the cHash parameter in the default configuration. This service has, of course, no configuration.

## PagePath (transform the current page id into a path)
This transformation service takes the given parameter value (as page id), builds the root line and then builds the path out of this root line. If the root line has only one item, an empty string is returned, because we are on the root page. If a page has the field "tx_naworkuri_exclude" set, the page is not shown in the path, useful for single view pages, that are always called with a detail parameter. Each page record is translated if the link has a language uid greater than 0.

The available properties are:
* Fields: List of fields to try for the page path, divided by "//". Defaults to "nav_title//title". The field "tx_naworkuri_pathsegment" is always tried first.
* PathSeparator: Character to place between the different page levels in the path. Defaults to "/".

### Configuration examples
#### Basic example
```xml
<TransformationConfiguration>
    <Name>id</Name>
    <Type>PagePath</Type>
    <Fields>nav_title//title</Fields>
</TransformationConfiguration>
```

#### Use special field first
```xml
<TransformationConfiguration>
    <Name>id</Name>
    <Type>PagePath</Type>
    <Fields>tx_seo_urlpart//nav_title//title</Fields>
</TransformationConfiguration>
```

#### Separate pages by "-"
```xml
<TransformationConfiguration>
    <Name>id</Name>
    <Type>PagePath</Type>
    <PathSeparator>-</PathSeparator>
</TransformationConfiguration>
```

## Plain (copy + math + wrap)
This is another simple but helpful service. First it only uses the parameters value as the path. Additionally it can do some math with the value, e.g. adding "1". At last it can wrap something around the mathed value. This is useful for pagination or offset parameters.

The available properties are:
* Math: Operation and operand separated by one space, e.g. "+ 1" or "/ 10".
* Wraps: List of wraps to be applied to the value with at least one entry.

### Configuration examples
#### Basic
```xml
<TransformationConfiguration>
    <Name>tx_myext_pi1[action]</Name>
    <Type>Plain</Type>
</TransformationConfiguration>
```

#### "+ 1" the value
```xml
<TransformationConfiguration>
    <Name>tx_news_pi1[@widget_0][currentPage]</Name>
    <Type>Plain</Type>
    <Math>+ 1</Math>
</TransformationConfiguration>
```
This would transform parameter value "0" to "1" in the url.

#### Divide the offset value
```xml
<TransformationConfiguration>
    <Name>tx_search_pi1[offset]</Name>
    <Type>Plain</Type>
    <Math>/ 10</Math>
</TransformationConfiguration>
```
This would transform an offset value of "30" into "3" in the url.

#### Real page example with wrap.
```xml
<TransformationConfiguration>
    <Name>tx_news_pi1[@widget_0][currentPage]</Name>
    <Type>Plain</Type>
    <Wraps>
        <Wrap>page-|</Wrap>
        <Wrap Language="0">seite-|</Wrap>
    </Wraps>
</TransformationConfiguration>
```
Expecting that language 0 is german, this would transform the page value of "1" into "seite-1" for german and "page-1" for all other languages.

## ValueMap (fixed mapping)
This transformation service uses a fixed mapping for the parameter value.

The available properties are:
* Mappings: List of "Mapping" tags. Each "Mapping" tag must contain at least one "Replacement" tag.

### Configuration examples
#### Language mapping
```xml
<TransformationConfiguration>
    <Name>L</Name>
    <Type>ValueMap</Type>
    <Mappings>
        <Mapping Value="0">
            <Replacement></Replacement>
        </Mapping>
        <Mapping Value="1">
            <Replacement>en</Replacement>
        </Mapping>
        <Mapping Value="2">
            <Replacement>fr</Replacement>
        </Mapping>
    </Wraps>
</TransformationConfiguration>
```
This would create urls with the language id "0" with no special path. Urls for language "1" would have "en" in the url. Urls for language "2" would have "fr" in the url.

#### Mapping actions for different languages
```xml
<TransformationConfiguration>
    <Name>tx_myext_pi1[action]</Name>
    <Type>ValueMap</Type>
    <Mappings>
        <Mapping Value="list">
            <Replacement>list</Replacement>
            <Replacement Language="0">liste</Replacement>
        </Mapping>
        <Mapping Value="search">
            <Replacement>search</Replacement>
            <Replacement Language="0">suche</Replacement>
        </Mapping>
        <Mapping Value="show">
            <Replacement></Replacement>
        </Mapping>
    </Wraps>
</TransformationConfiguration>
```
Urls to the list action would have "list" (default) or "liste" for language "0" in the path. Urls to the search action would have "search" or "suche" in the path. Urls to the show action would not have a special path segment. This could be useful, if you link to a separate single view page.