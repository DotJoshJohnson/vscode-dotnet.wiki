# EditorFeatures Class
 

Provides editor features such as change detection and UI integration.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;VSCode.Editor.EditorFeatures<br />
**Namespace:**&nbsp;<a href="N_VSCode_Editor">VSCode.Editor</a><br />**Assembly:**&nbsp;VSCode (in VSCode.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public class EditorFeatures
```

The EditorFeatures type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_Editor_EditorFeatures__ctor">EditorFeatures</a></td><td>
Creates a new EditorFeatures instance using the provided <a href="T_VSCode_LanguageServer">LanguageServer</a> instance.</td></tr></table>&nbsp;
<a href="#editorfeatures-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_VSCode_Editor_EditorFeatures_OnDidChangeConfiguration">OnDidChangeConfiguration</a></td><td>
An action invoked when the configuration has changed in VS Code.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_VSCode_Editor_EditorFeatures_OnDidChangeTextDocument">OnDidChangeTextDocument</a></td><td>
An action invoked when a text document is changed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_VSCode_Editor_EditorFeatures_OnDidChangeWatchedFiles">OnDidChangeWatchedFiles</a></td><td>
An action invoked when a watched file is changed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_VSCode_Editor_EditorFeatures_OnDidCloseTextDocument">OnDidCloseTextDocument</a></td><td>
An action invoked when a text document is closed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_VSCode_Editor_EditorFeatures_OnDidOpenTextDocument">OnDidOpenTextDocument</a></td><td>
An action invoked when a text document is opened.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_VSCode_Editor_EditorFeatures_OnDidSaveTextDocument">OnDidSaveTextDocument</a></td><td>
An action invoked when a text document is saved.</td></tr></table>&nbsp;
<a href="#editorfeatures-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_Editor_EditorFeatures_LogMessage">LogMessage</a></td><td>
Logs a message to the developer console in VS Code.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_Editor_EditorFeatures_ShowMessage">ShowMessage</a></td><td>
Shows a message in the VS Code UI.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_VSCode_Editor_EditorFeatures_ShowMessageAsync">ShowMessageAsync</a></td><td>
Shows a message in the VS Code UI and awaits an action by the user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#editorfeatures-class">Back to Top</a>

## See Also


#### Reference
<a href="N_VSCode_Editor">VSCode.Editor Namespace</a><br />