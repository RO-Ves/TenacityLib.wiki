# ITenacityModule
Any modules made for Tenacity need to implement this interface. If you have a project setup with a reference to TenacityLib your intellisense should tell you what you need to do. If you do not make a proper project, this is the interface:
```csharp
public interface ITenacityModule
{
    string Name { get; }
    string Description { get; }
    bool Enabled { get; set; }
    string Tab { get; }
    List<TenacityOption> Options { get; set; }
    void Start();
    void Cleanup();
}
```
More information regarding the TenacityOption class can be found [here]()

If you need any help with anything please feel free to ask in the Tenacity Client [discord](https://discord.gg/M8aJbYu55p)
otherwise this [guide]() should outline all of the things you need to know in order to start creating your own modules.