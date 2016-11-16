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