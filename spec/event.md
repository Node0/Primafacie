# Event Overview

## Event Model

An **Event** is the fundamental unit of emission in Primafacie.

It represents a **declared moment** in program execution, carrying both:

* a canonical textual trace (human + LLM readable)
* a structured envelope (machine-readable)

---

## Core Structure

```json
{
  "event_type": "STARTING",
  "message": "Loading configuration",
  "timestamp": "2026-04-02T19:22:31.123Z",
  "trace_id": "uuid-or-span-id",
  "callsite": {
    "function": "load_config",
    "file": "config.py",
    "line": 42
  },
  "context": {},
  "rendered_trace": ">>> STARTING >>> Loading configuration"
}
```

---

## Field Definitions

### event_type (string, required)

The semantic classification of the moment.

Examples:

* STARTING
* STATE
* SUCCESS
* FAILURE

This is the **only required semantic input from the programmer**.

---

### message (string, required)

Free-form human-readable content describing the moment.

---

### timestamp (string, required)

ISO-8601 timestamp of emission.

---

### trace_id (string, optional)

Identifier linking related events into a coherent execution arc.

Used for:

* tracing flows
* grouping operations
* reconstructing narratives

---

### callsite (object, optional but recommended)

Captures origin of emission.

```json
{
  "function": "string",
  "file": "string",
  "line": "number"
}
```

---

### context (object, optional)

Arbitrary structured metadata.

Examples:

* input parameters
* computed values
* environment state

---

### rendered_trace (string, required)

Canonical textual representation of the event.

This is a **first-class artifact**, not a derived afterthought.

---

## Design Principle

> The event is not a log record.
> It is a **semantic declaration with a dual representation**.

* The **trace** preserves cognition
* The **structure** preserves machine utility

---

## Minimal Emission Contract

At emission time, the programmer provides:

```python
Print("TYPE", "Message")
```

Everything else is derived or attached automatically.

---

## Guarantees

* Every event must have a stable rendered trace
* Every event must preserve its semantic type
* Structural metadata must never overwrite or distort the trace meaning

---

## Non-Goals

* Replacing full observability stacks
* Encoding arbitrary schemas into event_type
* Overloading the system with excessive metadata

---

## Summary

An Event in Primafacie is:

* minimal to emit
* rich to interpret
* stable across time
* legible to both humans and models
