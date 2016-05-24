1. Create a new .NET Core console project.<br />
  :construction: **TODO: Add Screenshot**

2. Install the NuGet package: `Install-Package VSCode`.<br />
  :construction: **TODO: Add Screenshot**

3. Spin up your language server!
  ```csharp
  using VSCode;
  using VSCode.Editor;

  namespace MyNamespace
  {
      static class MyClass
      {
          static void Main()
          {
              ServerCapabilities capabilities = new ServerCapabilities
              {
                  TextDocumentSync = TextDocumentSyncKind.Incremental
              };

              LanguageServer server = new LanguageServer(capabilities);
              EditorFeatures editor = new EditorFeatures(server);

              server.Start();
            
              editor.ShowMessage(MessageTypes.Info, "Hello from .NET!");

              server.Stop();
          }
      }
  }
  ```