# External Reference Concept

**Author:** Alex Virendra Sakha  
**Status:** Draft / Incomplete

## Intent

The External Reference Concept proposes extending a configuration-driven workflow so that a configuration row can reference an external execution definition rather than only the current CSV schema.

An internal reference points to behavior understood by the current configuration architecture. An external reference points to a separate workflow, script, or adapter that may use a different configuration model.

## Initial Model

```text
Current CSV row
      |
      +--> internal action handled by current orchestrator
      |
      +--> external reference
                 |
                 v
          reference resolver
                 |
                 v
       external adapter / workflow
```

## Key Principle

A CSV row should not directly execute arbitrary code. It should resolve a named, validated reference through a registry or adapter layer.

## Proposed Reference Fields

| Field | Purpose |
|---|---|
| `reference_type` | internal or external |
| `reference_id` | stable identifier |
| `target` | registered workflow or adapter |
| `schema_version` | expected input format |
| `parameters` | validated runtime values |
| `timeout` | execution limit |
| `failure_policy` | stop, retry, skip, or compensate |

## Safety and Reliability Requirements

- Allow-list registered targets.
- Validate schema versions before execution.
- Do not evaluate arbitrary paths or code from CSV.
- Use timeouts and bounded retries.
- Record correlation IDs and execution logs.
- Define rollback or compensation behavior where applicable.

## Relationship to Existing Concepts

This concept may overlap with plugin registries, service locators, workflow engines, command dispatchers, adapters, foreign-key-like references, and configuration-driven orchestration.

## Open Questions

1. Is the external target a script, service, workflow, or package?
2. How are parameters translated between schemas?
3. How is compatibility versioned?
4. Should execution be synchronous or asynchronous?
5. How are failures reported to the original orchestrator?

## Next Step

Create a small prototype with two incompatible configuration schemas connected through a validated reference registry and adapter.
