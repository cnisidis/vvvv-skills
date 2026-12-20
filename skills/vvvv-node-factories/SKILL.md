---
name: vvvv-node-factories
description: "Helps build dynamic node factories for vvvv gamma in C#: RegisterNodeFactory in an AssemblyInitializer, IVLNodeDescription / IVLPinDescription / FactoryBasedVLNode, generating one node per C# type (e.g. every subclass of a base, pins from settable properties) or per external file, keeping node logic testable without vvvv, and choosing between a factory and ImportAsIs + [ProcessNode]. Use when nodes should be generated rather than written one class at a time, when attribute import does not give the pins/order/categories needed, or when debugging a factory that registers but shows no nodes."
license: CC-BY-SA-4.0
compatibility: Designed for coding AI agents assisting with vvvv gamma development
metadata:
  author: Constantine Nisidis
  version: "1.0"
---

# Node factories

Tested on vvvv gamma 8 with VL.Core 2026.8.1 and .NET 10 (December 2026). The reference implementation is VL.Audio's
factory (see vvvv-node-libraries/examples.md). A factory generating one node per C# class, as described below, has
been used in vvvv.

## Factory or ImportAsIs?

| Use ImportAsIs + `[ProcessNode]` when | Use a node factory when |
| --- | --- |
| One hand-written class = one node, pins = the parameters of `Update` | Many nodes come from one pattern: every subclass of a base, every file in a folder |
| Getters should be separate nodes on the state output | Pins come from something other than a method signature (settable properties, a config, a shader) |
| The attributes give you the names, order and categories you need | You need control over pin order, names, defaults, categories at runtime |

For the ImportAsIs route, `HasStateOutput = true` plus `FragmentSelection = FragmentSelection.Explicit`, with
`[Fragment]` on the **constructor** and `Update`, gives one node with its inputs and the object as output; every other
public member becomes its own node on that output. Without `[Fragment]` on the constructor, the process has no
Create and VL shows a plain class instead of a process node.

## Procedure

```csharp
using VL.Core;
using VL.Core.CompilerServices;

[assembly: AssemblyInitializer(typeof(MyLib.Setup.Initialization))]

// Not in an imported namespace: this class must not become a node.
namespace MyLib.Setup
{
    public sealed class Initialization : AssemblyInitializer<Initialization>
    {
        public override void Configure(AppHost appHost)
        {
            appHost.RegisterNodeFactory("MyLib.Stages", MyNodeFactory.Create);   // unique id
            base.Configure(appHost);
        }
    }
}

internal static class MyNodeFactory
{
    public static NodeBuilding.FactoryImpl Create(IVLNodeDescriptionFactory factory)
    {
        var nodes = ImmutableArray.CreateBuilder<IVLNodeDescription>();
        foreach (var type in typeof(StageBase).Assembly.GetExportedTypes()
                     .Where(t => t.IsSubclassOf(typeof(StageBase)) && !t.IsAbstract))
            nodes.Add(new MyNodeDescription(factory, type));
        return new NodeBuilding.FactoryImpl(nodes.ToImmutable());
    }
}

internal sealed class MyPinDescription(string name, Type type, object? defaultValue, string summary) : IVLPinDescription, IInfo
{
    public string Name { get; } = name;
    public Type Type { get; } = type;
    public object? DefaultValue { get; } = defaultValue;
    public string Summary { get; } = summary;
    public string Remarks => "";
}

internal sealed class MyNodeDescription : IVLNodeDescription, IInfo
{
    public MyNodeDescription(IVLNodeDescriptionFactory factory, Type type) { /* build Inputs/Outputs */ }
    public IVLNodeDescriptionFactory Factory { get; }
    public string Name { get; }
    public string Category { get; }
    public bool Fragmented => false;
    public IReadOnlyList<IVLPinDescription> Inputs { get; }
    public IReadOnlyList<IVLPinDescription> Outputs { get; }
    public IEnumerable<global::VL.Core.Diagnostics.Message> Messages => [];
    public IObservable<object> Invalidated => Observable.Never<object>();
    public string Summary { get; }
    public string Remarks => "";
    public IVLNode CreateInstance(NodeContext context) => new MyNode(this, context);
}

internal sealed class MyNode(MyNodeDescription description, NodeContext context) : FactoryBasedVLNode(context), IVLNode
{
    private readonly MyNodeLogic _logic = new(description);   // testable without vvvv
    public IVLNodeDescription NodeDescription => description;
    public IVLPin[] Inputs => _logic.Inputs;
    public IVLPin[] Outputs => _logic.Outputs;
    public void Update() => _logic.Update();
    public void Dispose() { }
}
```

## Rules and pitfalls

- **Pins from properties**: take public settable instance properties in a stable order: base class first, then
  declaration order (`MetadataToken`). Reflection order alone is not guaranteed.
- **Defaults** come from a fresh instance, for value types only. **Summaries** come from `[Description]` or the XML docs.
- **Name/category**: `[DisplayName]` for names like "FFT"; derive the category from the sub-namespace so that folders map to
  categories, as ImportAsIs does.
- **`global::VL.Core`**: inside a namespace like `MyCompany.VL.Lib`, `VL.Core.Diagnostics` resolves to
  `MyCompany.VL.Core…` and fails to compile. Write `global::VL.Core.Diagnostics.Message`.
- **Apply only changed inputs** in `Update`. Setting every input every frame can trigger expensive work (rebuilds, allocation).
- **Testable logic**: `NodeContext.Default` is obsolete, so a `FactoryBasedVLNode` is hard to construct in a unit test. Put
  pin handling in a plain class (`MyNodeLogic` above) that tests can drive directly. Use `InternalsVisibleTo` for the test project.
- **Don't import the factory types**: keep descriptions/nodes `internal` and the initializer outside the ImportAsIs
  namespace. Otherwise they show up as nodes themselves.
- **Shared pin types**: the types on the pins (stream types, enums) still need an `ImportType`/`ImportAsIs` so that VL can
  show and connect them. Import each one in exactly one assembly. The same CLR type imported in two assemblies gives two VL
  symbols, and links between them turn red.
- Factories need the **built DLL**. With a .csproj reference from the .vl, keep the whole library on the same kind of
  reference.

## Checklist

- [ ] `[assembly: AssemblyInitializer]`, `RegisterNodeFactory` with a unique id, `base.Configure` called
- [ ] Descriptions and pins implement `IInfo` (tooltips); stable pin order
- [ ] Node logic in a plain class with tests (names, pin order, defaults, update behaviour)
- [ ] Pin types imported once; factory internals not imported
