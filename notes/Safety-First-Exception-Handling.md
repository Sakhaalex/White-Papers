# Safety-First Exception Handling for Hardware-Controlling Software

**Status:** Engineering note

## Principle

When software controls physical instruments or devices, exception handling is part of the safety architecture rather than merely an error-reporting mechanism.

## Recommended Rules

1. Define a safe state before execution.
2. Validate configuration before enabling outputs.
3. Use narrow exception types where possible; avoid broad `except Exception` blocks that silently continue.
4. On failure, execute deterministic cleanup: disable outputs, stop sequences, release resources, and record the failure.
5. Use `try/finally` or context managers so cleanup runs even when an operation fails.
6. Add timeouts to instrument operations.
7. Verify state after critical commands instead of assuming success.
8. Keep emergency shutdown paths independent of nonessential reporting.
9. Log timestamps, command IDs, instrument identity, configuration version, and correlation IDs.
10. Test failure paths deliberately: disconnected device, timeout, malformed configuration, partial execution, and report-generation failure.

## Important Distinction

"Use exception handling as much as possible" should not mean wrapping every line in a broad catch block. Excessive broad handling can hide faults and leave hardware in an unsafe state. The goal is explicit failure containment and reliable transition to a known safe state.
