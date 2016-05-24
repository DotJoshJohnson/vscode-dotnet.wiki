# LanguageServer Class
 

A Visual Studio Code language server implementation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;VSCode.LanguageServer<br />
**Namespace:**&nbsp;<a href="N_VSCode">VSCode</a><br />**Assembly:**&nbsp;VSCode (in VSCode.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public class LanguageServer
```

The LanguageServer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_LanguageServer__ctor">LanguageServer</a></td><td>
Creates a new LanguageServer instance that communicates on the current process' stdin and stdout.</td></tr></table>&nbsp;
<a href="#languageserver-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_VSCode_LanguageServer_OnExit">OnExit</a></td><td>
An action invoked when the "exit" method is received from the client.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_VSCode_LanguageServer_OnInitialize">OnInitialize</a></td><td>
An action invoked when the "initialize" method is received from the client. This action is optional to implement. The server will automatically handle the "initialize" request for you.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_VSCode_LanguageServer_OnUnhandledMessage">OnUnhandledMessage</a></td><td>
An action invoked when a message is not identified as a notification, request, or a response.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_VSCode_LanguageServer_ServerCapabilities">ServerCapabilities</a></td><td>
The ServerCapabilities instance provided when this server was initialized.</td></tr></table>&nbsp;
<a href="#languageserver-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_LanguageServer_SendNotification">SendNotification(String)</a></td><td>
Sends a notification message to the client.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_LanguageServer_SendNotification_1">SendNotification(String, Object)</a></td><td>
Sends a notification message to the client.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_LanguageServer_SendRequestAsync">SendRequestAsync(String)</a></td><td>
Sends a request message to the client and awaits a response.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_LanguageServer_SendRequestAsync_1">SendRequestAsync(String, Object)</a></td><td>
Sends a request message to the client and awaits a response.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_LanguageServer_SendResponseAsync">SendResponseAsync(String, Object)</a></td><td>
Sends a response to the client using the provided ID and result.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_LanguageServer_SendResponseAsync_1">SendResponseAsync(String, Object, Object)</a></td><td>
Sends a response to the client using the provided ID, result, and error.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_LanguageServer_Start">Start</a></td><td>
Starts the language server (enables sending and receiving messages).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_LanguageServer_Stop">Stop</a></td><td>
Stops the language server.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#languageserver-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_VSCode_LanguageServer_NotificationReceived">NotificationReceived</a></td><td>
An event fired when notifications are received from the client.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_VSCode_LanguageServer_RequestReceived">RequestReceived</a></td><td>
An event fired when requests are received from the client.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_VSCode_LanguageServer_ResponseReceived">ResponseReceived</a></td><td>
An event fired when responses are received from the client. The 
```
SendRequestAsync()
```
 method should be used instead of listening to this event when sending normal requests.</td></tr></table>&nbsp;
<a href="#languageserver-class">Back to Top</a>

## Examples

**C#**<br />
``` C#
ServerCapabilities capabilities = new ServerCapabilities
{
    TextDocumentSync = TextdocumentSyncKind.Incremental
};

LanguageServer server = new LanguageServer(capabilities);
EditorFeatures editor = new EditorFeatures(server);

server.Start();

editor.LogMessage(MessageType.Info, "Hello World!");
```


## See Also


#### Reference
<a href="N_VSCode">VSCode Namespace</a><br />