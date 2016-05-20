```csharp
using VSCode;
using VSCode.Editor;

namespace MyNamespace
{
    static class MyClass
    {
        static void Main()
        {
            LanguageServer server = new LanguageServer();
            EditorFeatureSet editor = server.ActivateFeatureSet<EditorFeatureset>();
            
            editor.ShowMessage(MessageTypes.Info, "Hello from .NET!");
        }
    }
}
```