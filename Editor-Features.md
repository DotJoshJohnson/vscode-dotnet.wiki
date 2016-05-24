## Actions
* `Action<DidChangeConfigurationParams> OnDidChangeConfiguration`
* `Action<DidChangeTextDocumentParams> OnDidChangeTextDocument`
* `Action<DidChangeWatchedFilesParams> OnDidChangeWatchedFiles`
* `Action<DidCloseTextDocumentParams> OnDidCloseTextDocument`
* `Action<DidOpenTextDocumentParams> OnDidOpenTextDocument`
* `Action<DidSaveTextDocumentParams> OnDidSaveTextDocument`

## Methods
* `void LogMessage(MessageType type, string message)`
* `void ShowMessage(MessageType type, string message)`
* `async Task<MessageActionItem> ShowMessageAsync(MessageType type, string message, params MessageActionItem[] actionItems)`
