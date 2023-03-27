# API Blocks

API blocks interface with third party APIs.

# Blocks

## QueryAndOr
Returns true/false for the given conditions in two input fields, generally used in API queries.

## NodeValue

* Returns the **keys/value** of the elements based on conditions that relate to the input node (a.k.a level)

## BuildAndExecuteURLQuery

![BuildAndExecuteURLQuery](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/BuildAndExecuteURLQuery.png?raw=true)

Build and execute URL query is the main block to access other APIs. There are five HTTP request types: Get, Post, Put, Patch, and Delete.

![Parameters](https://github.com/jituhooda/blocklyhelp/blob/main/Images/API/BuildAndExecuteURLQuery-Parameters.png?raw=true)

Requests can be sent with different parameters required for certain HTTP requests
* Body - The body of the HTTP request. The value should be a dictionary.
* Parameter - The parameters of the HTTP request. The value should be a dictionary.
* Service Suffix
* Headers - The headers of the HTTP request. The value should be a dictionary.
* Filter at Node - Filters out nodes that don't match the input.
* Time to Live - If set, how long in seconds the request should wait for a response before force continuing.
* Returns - If set, returns the keys/values of the input node, where node is the key of the response json
* Call Type - Determines if this API request is synchronous or asynchronous. I.e. if the execution of the blocks after this call should wait until the API gets a response.
** NOTE: If asynchronous, note that currently GET requests won't return a value.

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