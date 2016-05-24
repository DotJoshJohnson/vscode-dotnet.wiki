# EditorFeatures.ShowMessageAsync Method 
 

Shows a message in the VS Code UI and awaits an action by the user.

**Namespace:**&nbsp;<a href="N_VSCode_Editor">VSCode.Editor</a><br />**Assembly:**&nbsp;VSCode (in VSCode.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public Task<MessageActionItem> ShowMessageAsync(
	MessageType type,
	string message,
	params MessageActionItem[] actionItems
)
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="T_VSCode_Editor_MessageType">VSCode.Editor.MessageType</a><br />The type of message to show.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message text.</dd><dt>actionItems</dt><dd>Type: <a href="T_VSCode_Editor_MessageActionItem">VSCode.Editor.MessageActionItem</a>[]<br />A list of actions to present to the user.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="T_VSCode_Editor_MessageActionItem">MessageActionItem</a>)<br />\[Missing <returns> documentation for "M:VSCode.Editor.EditorFeatures.ShowMessageAsync(VSCode.Editor.MessageType,System.String,VSCode.Editor.MessageActionItem[])"\]

## See Also


#### Reference
<a href="T_VSCode_Editor_EditorFeatures">EditorFeatures Class</a><br /><a href="N_VSCode_Editor">VSCode.Editor Namespace</a><br />