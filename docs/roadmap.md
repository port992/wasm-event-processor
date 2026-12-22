# Roadmap

1. Compile a minimal C# WASI component and inspect its artifact.
2. Define a WIT greeting interface and invoke it with Wasmtime without JavaScript.
3. Investigate direct C# host-to-component invocation.
4. Implement a reusable event processor with host-independent core logic.
5. Explore component composition and runtime portability.
6. Benchmark startup, memory, artifact size and execution performance.
7. Investigate serverless environments and optional database/broker integrations.

## First milestone acceptance criteria
- Reproducible build and execution instructions.
- A valid component with a typed WIT export.
- Successful invocation with expected output, without JavaScript.
- Documented tooling versions and limitations.
