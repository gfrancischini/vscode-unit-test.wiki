The Test Tree Explorer and the Test Code Lens were created in a way to allow multiple test framework to run without having to touch basic ui code.
The protocol is currently under development but here is how it work until now. If you would like to contribute with another framework please open an issue and we can discuss.

![](https://github.com/gfrancischini/vscode-unit-test/blob/master/resources/doc/unittestprotocol.png)

## Implement your own Test Language Server

## Protocol

The protocol implementation is similar to the [Visual Studio Code Language Server](https://github.com/Microsoft/language-server-protocol/blob/gh-pages/specification.md)

### Base Protocol

The base protocol is implement using JSON RPC from [vscode-jsonrpc](https://www.npmjs.com/package/vscode-jsonrpc)

### Test Language Server Protocol

#### InitializeRequest

The initialize request is sent as the first request from the client to the server. 

_Request:_
method: 'initialize'
params: `InitializeParams `

_Response:_
result: `InitializeResult`

#### DiscoveryTestCasesRequest

The Discovery Test Cases request is sent when the client requests the server to find/update test cases

_Request:_
method: 'discoveryTestCases'
params: `DiscoveryTestCasesParams`

_Response:_
result: `DiscoveryTestCasesResult`


#### RunTestCasesRequest

The Run Test Cases request is sent when the client requests the server to run a set of tests

_Request:_
method: 'runTestCases'
params: `RunTestCasesParams`

_Response:_
result: `RunTestCasesResult`

#### TestCaseUpdateNotification
The test case update notification message is sent from the server to the client when the test case is updated

Notification:

* method: 'testCaseUpdate'
* params: `TestCaseUpdateParams`

#### DataOutputNotification
The data output notification message is sent from the server to the client for writing data to the output panel

Notification:

* method: 'dataOutput'
* params: `DataOutputParams`

#### DebugInformationNotification
The debug information notification message is sent from the server to the client with informations regarding the settings to start the debug
Notification:

* method: 'debugInformation'
* params: `DebugInformationParams`

#### CancelNotification
The cancel notification message is sent from the client to the server when a request is cancelled

Notification:

* method: 'cancel'
* params: `CancelNotification`

