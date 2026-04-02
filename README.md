# Primafacie

**Primafacie**: "on its face"

Primafacie makes what is usually inferred, reconstructed, or buried, **explicit** at the point of emission.

More specficially, Primafacie is a minimal semantic emission system for software.

It treats program output not as disposable logs, but as a **temporal causal language** that preserves how engineers think while building and debugging systems.

## Core Idea

Traditional logging assumes:

- logs are exhaust
- meaning is reconstructed later
- interpretation is outsourced to tools (Splunk, dashboards, LLMs)

Primafacie rejects that model.

Instead, it encodes meaning **at the moment of emission**, when the programmer already knows what kind of moment they are in.

## The Primitive

```
Print("TYPE", "Message")
```

This is not a logging call.

It is a **semantic declaration**.

The programmer supplies a single word describing the *nature of the moment*, and the system derives:

- timestamp
- callsite
- temporal positioning
- visual structure
- downstream interpretability

## Example

```
Print("STARTING", "Loading configuration")
Print("STATE", "Port resolved to 443")
Print("ATTEMPT", "Validating certificate")
Print("SUCCESS", "Certificate validation passed")
Print("COMPLETED", "Configuration loaded")
```

Rendered trace:

```
>>> STARTING >>> Loading configuration
~~~ STATE ~~~ Port resolved to 443
??? ATTEMPT ??? Validating certificate
^^^ SUCCESS ^^^ Certificate validation passed
<<< COMPLETED <<< Configuration loaded
```

This is not just formatted output.

It is a **recurrent topology of execution**.

## Why This Exists

Generic logging flattens meaning:

```
logger.info("loading config")
logger.info("validating certificate")
logger.info("done")
```

Everything becomes `INFO`.

This creates:

- semantic ambiguity
- downstream reconstruction cost
- reliance on external tooling to recover intent

Primafacie flips the trade:

> Emit cheap clarity now, avoid expensive interpretation later.

## Ontology (First Pass)

Primafacie encodes *cognitive posture*, not severity.

### Temporal / Process

- `STARTING`
- `PROGRESS`
- `COMPLETED`
- `ATTEMPT`

### World State

- `STATE`

### Outcome / Risk

- `SUCCESS`
- `FAILURE`
- `WARNING`
- `CRITICAL`
- `EXCEPTION`

### Contextual Signal

- `INFO`
- `DEBUG`
- `IMPORTANT`

These are not log levels.

They are **positions within an execution narrative**.

## The Deeper Shift

Primafacie treats logs as:

- narrative traces
- reasoning substrates
- training signals (for humans and LLMs)

Instead of:

- archival artifacts
- postmortem diagnostics only

A trace becomes something that can be:

- read
- grepped
- learned from
- modeled across sessions

## Architecture Philosophy

Primafacie preserves two layers:

### 1. Canonical Trace Surface

A stable, symbolic, human visible line:

```
>>> STARTING >>> ...
```

This is **not** a rendering artifact.

It is the **primary cognitive artifact**.

### 2. Structured Companion Layer

Machine readable metadata linked to the same event:

```
{
  "rendered_trace": ">>> STARTING >>> Loading configuration",
  "event_type": "STARTING",
  "timestamp": "...",
  "callsite": "...",
  "context": {}
}
```

This layer supports:

- indexing
- filtering
- transport
- storage

But it does not replace the trace.

## Design Principle

Primafacie performs:

> **semantic pre-decomplexification**
>
> Why 'pre'? because the programmer writes the type of event at time of code statement creation.

It captures meaning *before* it is lost.

## Why “Print”

The verb matters.

This is not:

```
logger.info(...)
```

It is closer to:

- declare this moment
- utter this event into the trace

The simplicity is intentional.

## What This Enables

- Faster debugging with less cognitive reconstruction
- Greppable, human readable execution narratives
- Stable patterns that LLMs can learn across sessions
- Reduced dependence on observability tooling for basic interpretation
- A shared symbolic language across teams, repos, and languages



## License

MIT
