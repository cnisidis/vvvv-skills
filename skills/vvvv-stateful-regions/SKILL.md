---
name: vvvv-stateful-regions
description: "Helps write stateful custom regions for vvvv gamma in C#: regions whose inner patch keeps state between calls, including regions that run their inner patch on their own thread (audio, sensors, worker loops) on the IRegion<TInlay> API. Covers the inlay interface, SetPatchInlayFactory and hot-swap, border inputs/outputs across threads, latching bool outputs, the app host on non-main threads, and disposal order. Use when building a region that must keep state per instance, run its patch per audio buffer/frame/event instead of per vvvv frame, or hand results back to the main loop. For the basic region flavors see vvvv-custom-nodes/regions.md."
license: CC-BY-SA-4.0
compatibility: Designed for coding AI agents assisting with vvvv gamma development
metadata:
  author: Constantine Nisidis
  version: "1.0"
---

# Stateful custom regions

Tested on vvvv gamma 8 with VL.Core 2026.8.1 and .NET 10 (December 2026). The `IRegion<TInlay>` thread pattern
below has been confirmed working in vvvv. Points marked *(source review)* come from reading library code and have
not been checked separately at runtime.

## Which flavor

| Need | Flavor |
| --- | --- |
| Inner patch keeps state, runs when the node runs (main loop) | Delegate region: `Func<TState> create` + update delegate. VL.Audio's AudioSignalRegion uses this. |
| Border control points, runs on the main loop | `ICustomRegion` (vvvv-custom-nodes/regions.md) |
| Inner patch runs **on another thread** or at another rate (per audio block, per analysis frame, per network packet) and results go back to the main loop | `IRegion<TInlay>` with your own thread (below) |

The state of an `IRegion<TInlay>` inner patch lives in the **inlay**: one instance per region node, kept between
calls. Its internal pads and process nodes keep their state like in any patch.

## Delegate regions: pitfalls *(source review)*

- **Inputs captured in the closure.** If the update delegate runs later or on another thread, reading node inputs
  through the closure gives whatever value was there at capture time, or a torn value. Pass inputs as delegate
  parameters, or copy them into a field the other thread reads atomically.
- **Torn output fields.** If one thread writes a struct or several fields and another reads them, the reader can see
  half of an update. Publish a reference to an immutable result (`Volatile.Write`), or use a lock.

## IRegion<TInlay> with its own thread

```csharp
using VL.Core;
using VL.Core.Import;
using VL.Core.PublicAPI;
using VL.Lib.Collections;

// 1. The inlay interface: declare it OUTSIDE the region class (VL's IfAssigned region does the same).
//    Its Update parameters become pins INSIDE the region.
public interface IMyRegionInlay
{
    void Update(Spread<MyFrame> frames);
}

[ProcessNode(Name = "MyRegion")]
[Region(SupportedBorderControlPoints = ControlPointType.Border)]
public sealed class MyRegion : IRegion<IMyRegionInlay>, IDisposable
{
    private readonly AppHost _appHost;
    private readonly ConcurrentDictionary<InputDescription, object?> _inputs = new();
    private readonly object _outputsGate = new();
    private readonly Dictionary<OutputDescription, object?> _outputs = new();
    private readonly HashSet<OutputDescription> _latched = new();
    private Func<IMyRegionInlay>? _factory;
    private IMyRegionInlay? _inlay;

    // 2. NodeContext is injected by VL (not a pin). Keep its AppHost for the worker thread.
    public MyRegion(NodeContext nodeContext) => _appHost = nodeContext.AppHost;

    // 3. Outer pins: settings in, health out. Main loop only.
    public void Update(out int processed, int someSetting = 1)
    {
        // Create the inlay on the main loop, from the factory, once.
        if (_inlay is null && _factory is not null)
            Volatile.Write(ref _inlay, _factory());
        // … start/reconfigure your worker here …
        processed = 0;
    }

    // 4. Your thread, once per frame/block/event.
    private void RunPatch(Spread<MyFrame> frames)
    {
        var inlay = Volatile.Read(ref _inlay);
        if (inlay is null)
            return;
        using var _ = _appHost.MakeCurrentIfNone();   // VL code needs AppHost.Current on this thread
        inlay.Update(frames);
    }

    // 5. Called again after every recompile. KEEP the existing inlay: VL forwards calls on it to the
    //    hot-swapped version, state included. Creating a new one would reset the patch's state on every edit.
    void IRegion<IMyRegionInlay>.SetPatchInlayFactory(Func<IMyRegionInlay> factory) => _factory = factory;

    // 6. Values crossing the border.
    void IRegion<IMyRegionInlay>.AcknowledgeInput(in InputDescription d, object? outer) => _inputs[d] = outer;          // main loop
    void IRegion<IMyRegionInlay>.RetrieveInput(in InputDescription d, IMyRegionInlay p, out object? inner) =>
        _inputs.TryGetValue(d, out inner);                                                                            // worker
    void IRegion<IMyRegionInlay>.AcknowledgeOutput(in OutputDescription d, IMyRegionInlay p, object? inner)       // worker
    {
        lock (_outputsGate)
        {
            _outputs[d] = inner;
            if (inner is true) _latched.Add(d);   // a one-frame true must survive until the main loop reads it
        }
    }
    void IRegion<IMyRegionInlay>.RetrieveOutput(in OutputDescription d, out object? outer)                        // main loop
    {
        lock (_outputsGate)
        {
            _outputs.TryGetValue(d, out outer);
            if (_latched.Remove(d)) outer = true;
        }
    }

    // 7. Stop the thread FIRST, then dispose the inlay, so the patch is never running while it is disposed.
    public void Dispose()
    {
        // … stop and join the worker …
        (Interlocked.Exchange(ref _inlay, null) as IDisposable)?.Dispose();
    }
}
```

## Rules

- **Inlay interface**: it must have an `Update`, must not inherit from other interfaces, and generics on it are untested (vvvv-custom-nodes/regions.md).
  Declaring it outside the region class follows VL.CoreLib's IfAssigned region.
- **No AppHost, no VL**: without `MakeCurrentIfNone()`, VL code on your thread throws
  `InvalidOperationException: No app host is installed on the current thread`. It shows up when hovering a pin inside the
  region (tooltips evaluate there), not only when nodes run.
- **Border inputs** arrive on the main loop and are read on your thread. A concurrent dictionary of the latest values is
  enough: the inner patch sees the newest value at the time of its run.
- **Border outputs**: the main loop reads the latest value written inside. When the inner patch runs several times per
  vvvv frame (e.g. per audio hop), intermediate values are lost. Latch bools (shown above), or use a queue for
  events that all must arrive.
- **Data that the region hands inside** (frames, buffers) can be reused objects. Tell users to read them in the same run
  and copy what they take out. A `Spread` built from a reused array changes under the reader's feet.
- **The inner patch runs on another thread.** Document that UI, rendering and main-thread-only nodes don't belong
  inside. Show a load/health output (time busy per period, dropped blocks, errors) on the outer node.
- **Rebuild only on structural change.** Restart the worker when shape settings change (channel count, frame size),
  not every frame and not when only connections change.

## Checklist

- [ ] `[ProcessNode]` + `[Region(SupportedBorderControlPoints = …)]` on the class; inlay interface outside it
- [ ] Constructor takes `NodeContext`; AppHost kept
- [ ] Inlay created once on the main loop; `SetPatchInlayFactory` only stores the factory
- [ ] Worker runs under `appHost.MakeCurrentIfNone()`
- [ ] Inputs: concurrent latest-value map. Outputs: locked, bools latched
- [ ] Dispose: stop the thread, then dispose the inlay
- [ ] A test (C#) that drives the region's worker without vvvv: a fake inlay implementing the interface
