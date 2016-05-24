# LanguageServer.OnInitialize Property 
 

An action invoked when the "initialize" method is received from the client. This action is optional to implement. The server will automatically handle the "initialize" request for you.

**Namespace:**&nbsp;<a href="6f1faaa2-75e2-be45-9bc5-2cb0ceeb9147">VSCode</a><br />**Assembly:**&nbsp;VSCode (in VSCode.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public Action<InitializeParams> OnInitialize { get; set; }
```

**VB**<br />
``` VB
Public Property OnInitialize As Action(Of InitializeParams)
	Get
	Set
```

**C++**<br />
``` C++
public:
property Action<InitializeParams^>^ OnInitialize {
	Action<InitializeParams^>^ get ();
	void set (Action<InitializeParams^>^ value);
}
```

**F#**<br />
``` F#
member OnInitialize : Action<InitializeParams> with get, set

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="3b6212a4-02d1-570a-f622-c5ba824f996d">InitializeParams</a>)

## See Also


#### Reference
<a href="814e2154-4349-5856-1643-41dbb1b6b213">LanguageServer Class</a><br /><a href="6f1faaa2-75e2-be45-9bc5-2cb0ceeb9147">VSCode Namespace</a><br />