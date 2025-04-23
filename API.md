# API Blocks

API blocks interface with third party APIs.

# Blocks

## QueryAndOr

![QueryAndOr Screenshot](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/QueryAndOr.png?raw=true)

Returns true/false for the given conditions in two input fields, generally used in API queries.

## NodeValue

![NodeValue Screenshot](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/NodeValue.png?raw=true)

Returns the **keys/value** of the elements based on conditions that relate to the input node (a.k.a level)

## JSONQuery

![JSONQuery Screenshot](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/JSONQuery.png?raw=true)

Parses through an input JSON string in the first input field and returns a value of the following type where the key matches the input name of the second input field.

Types
* table
  * Type: List of Dictionaries
* one-key
  * Type: Text
* one-value
  * Type: Object
* all-key
  * Type: List of Text
* all-value
  * Type: List of Objects
* all-keyvalue
  * Type: List of Dictionaries<Text, Object>
* all-childrenValue

## JSONQueryWhere

![JSONQueryWhere Screenshot](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/JSONQueryWhere.png?raw=true)

Similar to [JSONQuery](https://github.com/jituhooda/blocklyhelp/wiki/API#jsonquery), but selected values also have to match the input Where condition, where its inputs should be [NodeValue](https://github.com/jituhooda/blocklyhelp/wiki/API#nodevalue) or [QueryAndOr](https://github.com/jituhooda/blocklyhelp/wiki/API#queryandor).

## BuildAndExecuteQuery

![BuildAndExecuteQuery Screenshot](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/BuildAndExecuteQuery.png?raw=true)

**TODO**

## BuildAndExecuteURLQuery

![BuildAndExecuteURLQuery](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/BuildAndExecuteURLQuery.png?raw=true)

**DEPRECATED. Use ExecuteAPI instead.**

Build and execute URL query can be used to access other APIs. There are five HTTP request types: Get, Post, Put, Patch, and Delete.

![Parameters](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/BuildAndExecuteURLQuery-Parameters-v2.png?raw=true)

Requests can be sent with different parameters required for certain HTTP requests
* Body
  * The body of the HTTP request. The value should be a dictionary.
* Parameter
  * The parameters of the HTTP request. The value should be a dictionary.
* Service Suffix
* Headers
  * The headers of the HTTP request. The value should be a dictionary.
* Filter at Node
  * Filters out nodes that don't match the input.
* Time to Live
  * If set, how long the request should wait for a response before force continuing.
* Returns
  * If set, returns the keys/values of the input node, where node is the key of the response json
* Call Type
  * Determines if this API request is synchronous or asynchronous. I.e. if the execution of the blocks after this call should wait until the API gets a response.
  * NOTE: If asynchronous, note that currently GET requests won't return a value.

## ExecuteAPI

![ExecuteAPI Screenshot](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/ExecuteAPI.png?raw=true)

Builds and executes an API request. 

Create an API through the default popup. This will open the API builder menu. From this menu, you can configure parameters for the API request: body, query, headers, etc.

![APIPopup Menu Screenshot](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/APIPopup.png?raw=true)

Requests can be sent with different parameters required for certain HTTP requests
* Body
  * The body of the HTTP request. The value should be a dictionary.
* Parameter
  * The parameters of the HTTP request. The value should be a dictionary.
* Service Suffix
* Headers
  * The headers of the HTTP request. The value should be a dictionary.
* Filter at Node
  * Filters out nodes that don't match the input.
* Time to Live
  * If set, how long the request should wait for a response before force continuing.
* Returns
  * If set, returns the keys/values of the input node, where node is the key of the response json
* Call Type
  * Determines if this API request is synchronous or asynchronous. I.e. if the execution of the blocks after this call should wait until the API gets a response.
  * NOTE: If asynchronous, note that currently GET requests won't return a value.

## DataTransformationBlock

![DataTransformationBlock Screenshot](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/DataTransformationBlock.png?raw=true)

**TODO**

## DataTransformBlock

![DataTransformBlock Screenshot](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/DataTransformBlock.png?raw=true)

**TODO**

## AIModelBlock

![AIModelBlock Screenshot](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/AIModelBlock.png?raw=true)

Makes and returns the result of an API request to the given AI model with the given system prompt and user prompt.

## AgenticAISessionBlock

![AgenticAISessionBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/AgenticAISessionBlock.png?raw=true)
![AgenticAISessionBlock with optional parameters](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/AgenticAISessionBlock-Parameters.png?raw=true)

Creates a new session ID for the given Agentic AI model.

**NOTE: Does not work as of April 18, 2025**

## AgenticAIResponseBlock

![AgenticAIResponseBlock](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/AgenticAIResponseBlock.png?raw=true)
![AgenticAIResponseBlock with optional parameters](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/AgenticAIResponseBlock-Parameters.png?raw=true)

Queries the Agentic AI model and returns the AI response.

### Parameters

* Session ID -  REQUIRED. Takes a session ID as input. The AgenticAISessionBlock can generate a new ID for that model.
* Prompt - **Temporary.** Takes a variable as input. Additional information from the response is stored in this variable.
* Auto Scroll - When set for streaming and given a scroll panel, this scroll panel will automatically scroll to the end as streaming results come in.
* Stream to - When given a text element as input, the API will switch to streaming the results to the text object instead of waiting for the entire AI response to be sent over.

## ScheduleTaskBlock

![ScheduleTaskBlock Screenshot](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/ScheduleTaskBlock.png?raw=true)

Create a task that will automatically execute the blocks inside at the frequency specified by the "Reapeats Every" field until the end condition specified by the "Ends" field. This task can be stopped by calling the [StopScheduledTaskBlock](https://github.com/jituhooda/blocklyhelp/wiki/API#stopscheduledtaskblock).

## StopScheduledTaskBlock

![StopScheduledTaskBlock Screenshot](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/StopScheduledTaskBlock.png?raw=true)

Stops automatic execution of a task created by the [ScheduleTaskBlock](https://github.com/jituhooda/blocklyhelp/wiki/API#stopscheduledtaskblock).

# Specific APIs

## Zebra Printers - SendFileToPrinter

![Zebra Printer API](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/ZebraAPIExample.png?raw=true)

This explains how to use the SendFileToPrinter API from Zebra: https://developer.zebra.com/apis/sendfiletoprinter-model

Create two dictionaries: one for the body and one for the header.

The body contains two parameters:
* sn: The serial number of the target printer. The printer should be connected to the internet.
    * Default value: XXRAN222202382
* zpl_file: This can contain either a string of ZPL Code, or the actual name of a panel that contains the design and information of the label. 
    * Example: ![](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/ZebraAPIPanelNameExample.png?raw=true)

The header contains two parameters:
* tenant: The tenant key of the user
    * Default value: 6aad085f6d5cccbe70fc7e2f0dec9305
* apikey: The API key of the SendFileToPrinter request
    * Default value: lPmiGtG0NNexpecjZgO7tpWJF9ywHDko

The URL is: https://api.zebra.com/v2/devices/printers/send

### Setup

Make an account with Zebra and follow their instructions to get your SendFileToPrinter API key and tenant key.

Add your printer to your account to make sure that it's linked to your API key and tenant.

In the Zebra Printer Setup Utilities, make sure that the printer's language is set to accept 'ZPL.' On the Android app (Printer Setup Utilities), you can do this by connecting to the printer, then going to Device Language>Current Device Language>Set Device Language>Command Language>XML and ZPL (or Zebra Programming Language)