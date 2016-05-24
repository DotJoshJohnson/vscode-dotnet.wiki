# LanguageServer.SendResponseAsync Method (String, Object, Object)
 

Sends a response to the client using the provided ID, result, and error.

**Namespace:**&nbsp;<a href="N_VSCode">VSCode</a><br />**Assembly:**&nbsp;VSCode (in VSCode.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public Task SendResponseAsync(
	string id,
	Object result,
	Object error
)
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The ID that corresponds to the request the server is responding to.</dd><dt>result</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The result object.</dd><dt>error</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />An object representing an error or null if no error is applicable.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />\[Missing <returns> documentation for "M:VSCode.LanguageServer.SendResponseAsync(System.String,System.Object,System.Object)"\]

## See Also


#### Reference
<a href="T_VSCode_LanguageServer">LanguageServer Class</a><br /><a href="Overload_VSCode_LanguageServer_SendResponseAsync">SendResponseAsync Overload</a><br /><a href="N_VSCode">VSCode Namespace</a><br />