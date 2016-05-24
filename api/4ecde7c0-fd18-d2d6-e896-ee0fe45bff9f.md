# EditorFeatures.OnDidCloseTextDocument Property 
 

An action invoked when a text document is closed.

**Namespace:**&nbsp;<a href="5d97e743-77ab-1c0d-0683-38a83ccdff78">VSCode.Editor</a><br />**Assembly:**&nbsp;VSCode (in VSCode.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public Action<DidCloseTextDocumentParams> OnDidCloseTextDocument { get; set; }
```

**VB**<br />
``` VB
Public Property OnDidCloseTextDocument As Action(Of DidCloseTextDocumentParams)
	Get
	Set
```

**C++**<br />
``` C++
public:
property Action<DidCloseTextDocumentParams^>^ OnDidCloseTextDocument {
	Action<DidCloseTextDocumentParams^>^ get ();
	void set (Action<DidCloseTextDocumentParams^>^ value);
}
```

**F#**<br />
``` F#
member OnDidCloseTextDocument : Action<DidCloseTextDocumentParams> with get, set

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="71ac180f-6071-3489-c53c-5af4f2e5d1fb">DidCloseTextDocumentParams</a>)

## See Also


#### Reference
<a href="f124de13-4184-6b94-01bc-a57c394bd059">EditorFeatures Class</a><br /><a href="5d97e743-77ab-1c0d-0683-38a83ccdff78">VSCode.Editor Namespace</a><br />