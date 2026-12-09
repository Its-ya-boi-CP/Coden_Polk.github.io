---
layout: default
title: Enhancement Two — Algorithms
---

[Home / Self-Assessment](./) · [Code Review](code-review.html) · [Software Engineering](software-design.html) · [Algorithms](algorithms.html) · [Databases](databases.html)

---

# Enhancement Two: Algorithms and Data Structures

**Artifact:** Android Inventory Manager, continuing from Enhancement One. **Primary course outcomes:** 3 and 4, with 2 through technical communication.

## Why this artifact?

Inventory is a good practical example for comparing search methods. The original app listed items in alphabetical order, but it did not have a reusable search component or algorithm comparison.

## Enhancements

The new **InventorySearchEngine** maintains a sorted snapshot of normalized product names. It uses a **binary-search lower bound** to find the first candidate for a case-insensitive **prefix search**, then scans the matching names. It also provides low-stock and out-of-stock filters, name/quantity sorting, and a matching-item count. The index refreshes after inventory changes rather than querying SQLite for each keystroke.

The matching rule is explicit: `lap` matches `Laptop`, but `top` does not; this is prefix search, not substring search.

## Algorithm trade-offs

| Operation | Approximate cost | Trade-off |
|---|---|---|
| Build index | `O(n log n)` | Rebuild cost and `O(n)` extra space |
| Indexed prefix lookup | `O(log n + k)` | `k` candidate matches before sorting |
| Linear baseline | `O(n)` | Simple; may suit tiny inventories |
| Optional result sorting | `O(r log r)` | Additional work for `r` results |

## Verification and reflection

The standalone Java verifier passed **65 assertions**. Timing samples compare indexed and linear searches but are environment-dependent and exclude index-build time; they are not Android benchmarks. A full Android Studio build and UI test still need verification.

The enhancement taught me to define the exact behavior of a search, compare alternatives fairly, and test edge cases instead of assuming an algorithm is always faster.

## Download code and narrative

- [Original source (.zip)](CS499_Original_Inventory_Manager.zip)
- [Enhancement Two source (.zip)](CS499_Enhancement_Two_Algorithms.zip)
- [Enhancement Two Word narrative (.docx)](CS499_Enhancement_Two_Algorithms_Narrative.docx)
- [Read the full narrative online](assets/narratives/enhancement-two.html)

[Original mobile development repository](https://github.com/Its-ya-boi-CP/Mobile_Development-).
