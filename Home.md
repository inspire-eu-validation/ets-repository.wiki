The pages will be moved to http://docs.etf-validator.net/Developer_manuals/Developing_Executable_Test_Suites.html.

This wiki documents how to write Executable Test Suites for ETF. 

How this is done is different for each test engine supported by ETF as each Executable Test Suite is a file that the test engine reads and processes to execute the tests. This file will typically reference other files that are also required to execute the Executable Test Suite.

## Testing XML documents (test engine: BaseX)

See [here](https://github.com/interactive-instruments/ets-repository/wiki/BaseX:-Testing-XML-documents).

## Testing web services (test engine: SoapUI)

(to be added)

## Custom types referenced by Executable Test Suites

Custom types must be located in the directory `include-metadata` to be referenced by an Executable Test Suite.

### Translation Template Bundles

(TODO)

Convention: Messages for manual tests shall have a name starting with "TR.manual.".

### Tags

Items may be associated with tags. If `etf:ExecutableTestSuite`s are associated with tags, the ETF web application groups the Executable Test Suites by tags.

```xml
    <tags>
        <tag ref="EID7f57420f-b228-41ae-9467-86e7ffef6e7e"/>
    </tags>
```
where the tag is declared in XML (in a separate document, in the include-metadata directory) as:

```xml
<Tag xmlns="http://www.interactive-instruments.de/etf/2.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xsi:schemaLocation="http://www.interactive-instruments.de/etf/2.0 http://services.interactive-instruments.de/etf/schema/service/service.xsd"
id="EID7f57420f-b228-41ae-9467-86e7ffef6e7e">
    <label>Data sets in GML</label>
    <description>Tests for conformance classes specific to data sets encoded in GML.</description>
    <!-- Tagged items are ordered by priority in the User interface. Lower values are sorted before higher values. -->
    <priority>200</priority>
</Tag>
```

