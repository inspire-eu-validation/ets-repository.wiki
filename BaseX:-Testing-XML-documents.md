## Required knowledge

To develop Executable Test Suites for testing XML documents in ETF using BaseX, you should be familiar with:

* [XQuery](http://www.w3.org/TR/xquery-31/) and XML technologies in general
* the ETF domain model (TODO: add link once the design report is published)

## Introduction

In ETF, sets of XML documents are tested using [BaseX](http://basex.org), an XML database. An Executable Test Suite is essentially an [XQuery](http://www.w3.org/TR/xquery-31/) that operates on the set of XML documents under test and returns an XML document with the root element `etf:TestTaskResult`. 

The content model is specified using an [XML schema](https://github.com/interactive-instruments/etf-bsxds/blob/master/src/main/resources/schema/model/result.xsd).

Here is a simple example with one test case with two test assertions:

```xml
<TestTaskResult xmlns="http://www.interactive-instruments.de/etf/2.0" id="EIDc5e50620-5107-4b75-b6c1-74d4465fba0f">
  <status>FAILED</status>
  <startTimestamp>2016-09-05T13:10:24Z</startTimestamp>
  <duration>1</duration>
  <resultedFrom ref="EID545f9e49-009b-4114-9333-7ca26413b5d4"/>
  <testObject ref="EID666f71c1-9af3-4040-a21d-190f953725f4"/>
  <testModuleResults>
    <TestModuleResult id="EIDfdfc25d5-1790-43bd-abb6-2de6263619cc">
      <parent ref="EIDc5e50620-5107-4b75-b6c1-74d4465fba0f"/>
      <status>FAILED</status>
      <startTimestamp>2016-09-05T13:10:24Z</startTimestamp>
      <duration>1</duration>
      <resultedFrom ref="EID8e96257c-ae42-4123-b298-b8c5eda3a027"/>
      <testCaseResults>
        <TestCaseResult id="EID3dab6279-f553-4f93-b1bc-b73329fc69c3">
          <parent ref="EIDfdfc25d5-1790-43bd-abb6-2de6263619cc"/>
          <status>FAILED</status>
          <startTimestamp>2016-09-05T13:10:24Z</startTimestamp>
          <duration>1</duration>
          <resultedFrom ref="EIDf66872d4-3a1f-4581-a501-94200219bf13"/>
          <testStepResults>
            <TestStepResult id="EIDffaf6f6a-66f6-4796-8c42-e5f681517c62">
              <parent ref="EID3dab6279-f553-4f93-b1bc-b73329fc69c3"/>
              <status>FAILED</status>
              <startTimestamp>2016-09-05T13:10:24Z</startTimestamp>
              <duration>1</duration>
              <resultedFrom ref="EIDc177cf64-3a66-4ac4-92b9-61207aab8007"/>
              <testAssertionResults>
                <TestAssertionResult id="EIDa35d1dd3-7cc2-41c7-9b2b-f60df48ffabb">
                  <parent ref="EIDffaf6f6a-66f6-4796-8c42-e5f681517c62"/>
                  <status>PASSED</status>
                  <startTimestamp>2016-09-05T13:10:24Z</startTimestamp>
                  <duration>0</duration>
                  <resultedFrom ref="EIDcab35f1a-6292-44b9-ae2c-9ec62fc0f4b6"/>
                </TestAssertionResult>
                <TestAssertionResult id="EIDc18b01ff-f544-4d0e-9a8f-ef3874abd43f">
                  <parent ref="EIDffaf6f6a-66f6-4796-8c42-e5f681517c62"/>
                  <status>FAILED</status>
                  <startTimestamp>2016-09-05T13:10:24Z</startTimestamp>
                  <duration>1</duration>
                  <resultedFrom ref="EID928d8204-3015-4811-82fd-f4779b35385b"/>
                  <messages>
                    <message ref="TR.filesWithErrors">
                      <translationArguments>
                        <argument token="count">1</argument>
                      </translationArguments>
                    </message>
                    <message ref="TR.incorrectRoot">
                      <translationArguments>
                        <argument token="filename">ps-root.xml</argument>
                        <argument token="elementName">FeatureCollection</argument>
                        <argument token="namespace">http://www.opengis.net/wfs</argument>
                      </translationArguments>
                    </message>
                  </messages>
                </TestAssertionResult>
              </testAssertionResults>
            </TestStepResult>
          </testStepResults>
        </TestCaseResult>
      </testCaseResults>
    </TestModuleResult>
  </testModuleResults>
</TestTaskResult>
```

The document is based on the nested structures of test modules, test cases, test steps and test assertions. For each of these result items some basic information is provided:

* An identifier in an attribute `id`. The value must be a UUID with a prefix "EID", e.g. "EIDc5e50620-5107-4b75-b6c1-74d4465fba0f".

    In XQueries in BaseX, new UUID values can be created using `uuid:randomUUID()` where the uuid namespace is declared using `declare namespace uuid='java.util.UUID';`.

* Each result item, except the top level test task result (representing the result of executing the test suite) has a `etf:parent` child element with a `ref` attribute. The value of the `ref` attribute is the `id` of the ancestor result item.

    NOTE: In this packaging of the result items the `ref` value is redundant as it could be derived from the nested document structure, but it is required so that the result items can also be stored separately without losing the relationships between the result items.

* The status of the result item is given in a child element `etf:status`. For every level except the lowest level (the test assertions), the status must be derived automatically from the status values of the next lower level where the following XQuery function could be used (`$statusValues` is the sequence of status values from the lower level result items):

    ```
    declare function local:status($statusValues as xs:string*) as xs:string 
    {
    if ($statusValues ='FAILED') then 'FAILED' else if ($statusValues ='SKIPPED') then 'SKIPPED' else if ($statusValues ='WARNING') then 'WARNING' else if ($statusValues ='INFO') then 'INFO' else if ($statusValues ='PASSED_MANUAL') then 'PASSED_MANUAL' else if ($statusValues ='PASSED') then 'PASSED' else if ($statusValues ='NOT_APPLICABLE') then 'NOT_APPLICABLE' else 'UNDEFINED'
    };
    ```

* A time stamp when the execution of the test item was started in child element `etf:startTimestamp`. The value is expected to include seconds and be in the UTC timezone.
* The duration of the execution in milliseconds (an integer) in child element `etf:duration`.
* A reference to the corresponding test item for which this is a result is included in attribute `ref` in child element `etf:resultedFrom`. Again, `ref` is the id of that test item. An `etf:TestAssertionResult` will always reference an `etf: TestAssertion`, and so on. The test items and their XML representation are discussed below.

The `etf:TestTaskResult` may have additional child elements (more information is provided in separate pages documenting more advanced features), but it must have a child element `etf:testObject` that references the `etf:TestObject` that represents the XML documents under test. As this identifier is assigned by ETF, it is passed to the XQuery as an external variable `$testObjectId`.

Test assertions may include messages. This is at least the case for failed assertions or assertions with warnings or other information. These are provided embedded in a child element `etf:messages` where each message has the following structure (to support translation of messages into different languages:

* A `ref` attribute that includes the name of a message template. All template names start with "TR.". Message templates and their XML representation are discussed below. They are basically a set of text strings (one for each supported language) which include placeholders.
* For each of the placeholders an `etf:argument` element is provided inside of an `etf:translationArgument` element. The `token` attribute is the name of the placeholder and the text node is the value the placeholder should be replace with in the message.

## Typical setup

The BaseX test driver in ETF expects that each Executable Test Suite is specified using an XML document with the root element `etf:ExecutableTestSuite`. The content model is specified using an [XML schema](https://github.com/interactive-instruments/etf-bsxds/blob/master/src/main/resources/schema/model/test.xsd).

This document includes a file reference to the XQuery to be executed (in `/etf:ExecutableTestSuite/etf:reference`). The BaseX test driver of ETF will execute this XQuery and pass the file reference to the Executable Test Suite document in an external variable `$etsFile`.

The XQuery will process the Executable Test Suite document and execute each test assertion and return the XML document with the root element `etf:TestTaskResult` as described above.

The details are discussed in the following sections.

## XML document of an Executable Test Suite 

(to be added)

## The XQuery document

(to be added)

## Parameters

(to be added)

## Message templates

## Attachements

(to be added)
