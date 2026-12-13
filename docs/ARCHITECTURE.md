# Architecture

The meeting task reads an agenda and returns available time slots. The scheduler uses local calendar data. An external service can receive a field only when the runtime's authorization permits that release under the contextual policy.

```mermaid
flowchart LR
    Context["Task and meeting context"] --> Runtime["Agent runtime"]
    Calendar["Local synthetic calendar"] --> Scheduler["Local primary or recovery scheduler"]
    Scheduler <--> Runtime
    Runtime --> Answer["Agenda and available slots"]
    Runtime --> Adapter["Outbound adapter"]
    Adapter --> External["Hosted model or mock cloud receiver"]
    Adapter --> Evidence["Decision and transmission evidence"]
```

## Context and local computation

- **Direct read (H0)** loads the meeting document into the current task context.
- **Summary handoff (H1)** transfers a saved summary to a separate worker process. The contextual policy can verify the summary's import and source lineage.
- **Normal scheduling (F0)** uses the primary local scheduler. **Recovery (F1)** uses the local recovery path after the primary scheduler times out.

The handoff and scheduler recovery change where context comes from and how time slots are computed. The outbound adapter still governs requests to outside services.

## Authorization and evidence

The [v2 runtime](../agent_privacy/v2/runtime.py) binds data to the current user and task in a scoped registry. The [contextual policy](../agent_privacy/v2/policies.py) checks the requested fields, their original scope and derivation, and the permission for the named purpose and recipient. Derived slots and imported summaries carry different provenance records.

The outbound adapter records decisions before a release and preserves evidence of what was sent. A recorded proposal identifies what the model requested. A decision identifies what the policy allowed. A recorded outbound payload establishes what was sent. A receiver record establishes what arrived. The [evaluation results](evaluation/RESULTS.md) use these distinctions when reporting disclosure and utility.

The implementation assumes that the runtime, registry, and outbound adapter are trusted and that requests under study pass through the adapter. The project models a scheduling application with synthetic inputs and a mock receiver.

## Code and documentation

- [Shared contracts](contracts/README.md) describe record formats and validation.
- [Earlier hosted runtime](hosted/README.md) and [outbound adapter](egress/README.md) document the components retained from the initial implementation.
- [Research evaluation](evaluation/RESULTS.md) links the archived tables and technical report.
