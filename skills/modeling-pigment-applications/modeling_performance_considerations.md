# Modeling Performance Considerations

## Introduction

Performance considerations should be part of modeling decisions from the start. This guide covers dimensional design, table management, and architectural patterns that affect performance.

For comprehensive performance optimization guidance including formula optimization, sparsity management, and troubleshooting slow calculations, see the `skill:optimizing-pigment-performance`.

## Dimension Growth Impact

### The 1G Cells Problem

Having a billion cells in a metric, even if most are blank, can cause increased processing time, memory usage, and slower recalculation or rendering in both formulas and views.

When dimensions grow, total possible cells grow exponentially:

- 1,000 products × 1,000 customers × 1,000 months = 1 billion cells

### Mitigation Strategies

1. Use properties instead of dimensions where possible
2. Use transaction lists for high-cardinality data
3. Apply access rights to limit scope
4. Use formula-driven subsets to limit active data only when appropriate; see [List Subsets](./modeling_subsets.md) for when to use subsets vs filters and for data-loss risks and safe patterns.

## Combination Masks / Boolean scoping

Limit which dimension combinations are valid to reduce cell count.

A combination mask is a technique to ensure calculations only occur for valid combinations of dimension items, improving performance by reducing unnecessary data.
**Example with a Multidimensional Metric:** Suppose you have a Boolean metric called `IsValidCombination` with multiple dimensions (for example, Product and Region). You can use it in your formula like this:

`IF(IsValidCombination, SalesAmount, BLANK)`

Here, `IsValidCombination` is TRUE only for valid product-region pairs. The formula calculates `SalesAmount` only where the combination is valid, leaving other cells blank. This approach helps keep your model efficient.

## Table Consolidation Strategies

- Split large tables into focused smaller tables
- Use hidden metrics for intermediate calculations
- Consolidate related metrics into tables

## View Management

- Limit dimensions in views (3-5 max)
- Use filters to reduce data volume
- Consider view truncation limits

## Diagnosing Bottlenecks: Anti-Patterns vs. Observed Slowness

Formula anti-patterns (ISBLANK, ADD, PREVIOUS) create **densification or cardinality risk** but are **not necessarily the root cause of observed slowness**. Before attributing a performance problem to a formula pattern:

1. Identify which metrics are actually slow (high avg execution time, flagged as bottlenecks).
2. Check whether *those* slow metrics contain the anti-pattern.
3. If there is **no overlap**, the pattern is a **latent risk** to clean up separately — not the cause of current slowness.

**The actual root cause of Pigment calculation bottlenecks** is almost always: large real stored cell count (actual sparse size, not theoretical max) combined with high downstream dependency count that cascades recalculations. The fix is filtering earlier in the formula with an `IF` condition to reduce scope before it fans out.

**Framing in audits / recommendations:**
- Anti-pattern metrics overlap with slow metrics → "root cause / contributing factor"
- No overlap → "latent densification risk — preventive cleanup, not current cause"

For comprehensive performance diagnosis and profiling workflow, see `skill:optimizing-pigment-performance`.

## See Also

- `skill:optimizing-pigment-performance`
- [Modeling Principles](./modeling_principles.md)
