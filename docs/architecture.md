# Architecture

The primary artifact is a reusable WebAssembly component.

- Core: host-independent C# processing logic.
- Component: WIT bindings and WASI integration.
- Host: initially Wasmtime; investigate direct invocation from a .NET host.

Initial candidates: .NET 10, NativeAOT, componentize-dotnet, WASI 0.2 and WIT. Compatibility is a hypothesis to validate, including support for component invocation from C# hosts. WASI applications are a secondary experiment. Cloudflare Workers and newer WASI versions are future investigations, not dependencies.
