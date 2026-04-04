<details type="reasoning" done="true" duration="18">

# Ontology Overview
w
Primafacie defines a semantic ontology of execution moments.

This is **not a severity system**. It is a **cognitive classification system**.
ds
Each event type encodes how the programmer relates to the process at that moment.

## Primary Axes

### 1. Temporal / Process Role
Defines position within an execution arc.
- **STARTING** $\rightarrow$ entering a routine
- **PROGRESS** $\rightarrow$ mid-execution movement
- **COMPLETED** $\rightarrow$ exiting a routine
- **ATTEMPT** $\rightarrow$ initiating an uncertain action

### 2. World Description
Captures the current shape of the system.
- **STATE** $\rightarrow$ snapshot of reality

### 3. Outcome / Risk
Represents evaluation of results.
- **SUCCESS** $\rightarrow$ intended result achieved
- **FAILURE** $\rightarrow$ intended result not achieved
- **WARNING** $\rightarrow$ degraded or risky condition
- **CRITICAL** $\rightarrow$ severe system risk
- **EXCEPTION** $\rightarrow$ unexpected runtime disruption

### 4. Contextual Signal
Low-priority or auxiliary signals.
- **INFO** $\rightarrow$ neutral informational note
- **DEBUG** $\rightarrow$ diagnostic detail
- **IMPORTANT** $\rightarrow$ elevated attention signal

## Key Distinction

| Traditional Logging                     | Primafacie                                 |
| :-------------------------------------- | :----------------------------------------- |
| Compresses meaning into severity levels | Expands meaning into **cognitive posture** |
| Focuses on "How bad is it?"             | Focuses on "What kind of moment is this?"  |

## Ontological Integrity

### Rules
- Each `event_type` must represent a distinct mental stance.
- Event types must not collapse into synonyms.
- **Avoid overgrowth**: Keep the vocabulary tight and meaningful.

### Anti-Pattern: INFO Collapse
```python
logger.info("starting")
logger.info("state")
logger.info("done")
```

This destroys:
- Temporal clarity
- Causal structure
- Interpretability

## Canon vs. Extension

Two possible futures:

### Closed Canon (Default)
- Fixed set of event types
- Strong cross-project consistency
- Better LLM prior formation

### Extensible Ontology
- User-defined event types
- Domain-specific semantics
- Risk of fragmentation

### Recommended Approach (Early Stage)
Start with a closed core ontology. Allow controlled extension via:
- **Namespacing**
- **Prefixing** (e.g., `DB.STATE`, `NET.ATTEMPT`)

## Mental Model

Each event answers:
> **"What kind of moment is this?"**

Instead of:
> **"How severe is this?"**

## Compression Insight

The ontology is a compression scheme for cognition:
- One word replaces a paragraph of implicit intent
- Preserves meaning at the moment of authorship

## Summary

Primafacie ontology is:
- **Minimal**
- **Expressive**
- **Stable**
- **Aligned** with how engineers actually think during execution