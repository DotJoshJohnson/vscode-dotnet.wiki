# LanguageServer Events
 

The <a href="T_VSCode_LanguageServer">LanguageServer</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_VSCode_LanguageServer_NotificationReceived">NotificationReceived</a></td><td>
An event fired when notifications are received from the client.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_VSCode_LanguageServer_RequestReceived">RequestReceived</a></td><td>
An event fired when requests are received from the client.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_VSCode_LanguageServer_ResponseReceived">ResponseReceived</a></td><td>
An event fired when responses are received from the client. The 
```
SendRequestAsync()
```
 method should be used instead of listening to this event when sending normal requests.</td></tr></table>&nbsp;
<a href="#languageserver-events">Back to Top</a>

## See Also


#### Reference
<a href="T_VSCode_LanguageServer">LanguageServer Class</a><br /><a href="N_VSCode">VSCode Namespace</a><br />