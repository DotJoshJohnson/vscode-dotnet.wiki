# LanguageServer.OnInitialize Property 
 

An action invoked when the "initialize" method is received from the client. This action is optional to implement. The server will automatically handle the "initialize" request for you.

**Namespace:**&nbsp;<a href="N_VSCode">VSCode</a><br />**Assembly:**&nbsp;VSCode (in VSCode.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public Action<InitializeParams> OnInitialize { get; set; }
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(<a href="T_VSCode_InitializeParams">InitializeParams</a>)

## See Also


#### Reference
<a href="T_VSCode_LanguageServer">LanguageServer Class</a><br /><a href="N_VSCode">VSCode Namespace</a><br />