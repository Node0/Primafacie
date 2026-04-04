# Rendering Philosophy

Rendering in Primafacie is not decoration.  
It is the visual encoding of process topology.

## Rendered Trace

### Key Characteristics

- **Human-readable**: Easy for operators to parse at a glance.
- **Grep-friendly**: Searchable via standard CLI tools.
- **LLM-ingestible**: Structured for high-fidelity model parsing.
- **Semantically meaningful**: Every character carries weight.
- **Canonical Form**: A single source of truth for event representation.

### Event Type Rendering

The standard format for a rendered line is:

```
[GLYPH BLOCK] [EVENT_TYPE] [GLYPH BLOCK] [Message]
```

**Example:**



\>>> STARTING >>> Loading configuration

\~~~ STATE ~~~ Port resolved to 443

^^^ SUCCESS ^^^ Certificate validation passed

<<< COMPLETED <<< Configuration loaded

### Glyph System

Glyphs visually encode event type categories.

**Temporal**

- `STARTING` $\rightarrow$ `>>>`
- `PROGRESS` $\rightarrow$ `vvv`
- `COMPLETED` $\rightarrow$ `<<<`

**State**

- `STATE` $\rightarrow$ `~~~`

**Attempt / Uncertainty**

- `ATTEMPT` $\rightarrow$ `???`

**Outcomes**

- `SUCCESS` $\rightarrow$ `^^^`
- `FAILURE` $\rightarrow$ `xxx`

**Risk**

- `WARNING` $\rightarrow$ `!!!`
- `CRITICAL` $\rightarrow$ `!!!`
- `EXCEPTION` $\rightarrow$ `!!!` or `***`

------

## Design Constraints

### 1. Stability

Glyph mappings should change rarely and deliberately. Consistency builds:

- **Operator intuition**
- **Muscle memory**
- **Model priors**

### 2. Density

Rendering must:

- Maximize signal per character
- Avoid verbosity
- Remain readable in high-velocity streams

### 3. Greppability

Text must remain:

- Plain ASCII-friendly
- Searchable
- Line-oriented

### 4. LLM Compatibility

Rendering should:

- Create repeatable patterns
- Reinforce temporal structure
- Avoid ambiguity

------

## Canonical vs. Thematic Rendering

Two layers can exist within the system:

### Canonical Rendering (Default)

*Used for: Logs, terminals, and long-term storage.*

- Strict and stable.
- Focused on data integrity and searchability.

### Thematic Rendering (Optional)

*Used for: UIs, dashboards, and visualizations.*

- May include colors, animations, or alternate glyphs.
- **Constraint**: Must always preserve the underlying semantic mapping of the Canonical form.

------

## Rendering Pipeline

1.  **Event emitted**
2.  **`event_type` resolved**
3.  **Glyph mapping applied**
4.  **Message appended**
5.  **Final line produced**

------

## Anti-Patterns

Do not treat rendering as:

- Arbitrary formatting
- Interchangeable styling

Doing so breaks **pattern recognition**, **semantic continuity**, and **LLM learning signals**.

> ### Key Principle
>
> **The rendered trace is a language, not a skin.**

------

## Future Directions

- Multi-line structured traces
- Nested trace visualization
- Timeline / arc rendering
- Density scaling for high-volume systems

## Summary

Rendering in Primafacie:

- Encodes meaning visually
- Reinforces temporal causality
- Acts as a shared symbolic language across systems