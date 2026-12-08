---
layout: default
title: Enhancement Three — Databases
---

[Home / Self-Assessment](./) · [Code Review](code-review.html) · [Software Engineering](software-design.html) · [Algorithms](algorithms.html) · [Databases](databases.html)

---

# Enhancement Three: Databases

**Artifact:** Android Inventory Manager, continuing from Enhancements One and Two. **Primary course outcomes:** 4 and 3, with partial evidence toward 5 and 2.

## Why this artifact?

The original SQLite database stored an item's present stock quantity but no history of how it changed. I selected this project to show that database design includes data integrity, version upgrades, and supporting useful application behavior.

## Enhancements

- **Versioned migration:** database version 1 to 2 adds an `inventory_history` table and indexes without dropping inventory or user tables.

- **History records:** CREATED, UPDATED, and DELETED events store original item ID, name snapshot, before/after quantity, and timestamp.

- **Atomic changes:** inventory modifications and related history entries are grouped within transactions.

- **Deleted items:** snapshots preserve useful historical data even when an active item is deleted.

- **History screen:** a bounded, read-only display of recent events.

## Trade-offs and reflection

History uses more storage and adds work to write operations, but it explains changes and reduces the risk of misleading partial records. A database upgrade cannot reconstruct events that happened before tracking began. The work emphasized failure testing, rollback behavior, and the difference between current state and recorded history.

## Verification and security limits

Standalone verification passed **11 Java history-model/service assertions** and **8 SQLite schema/transaction smoke checks**, plus the earlier **65 Java search assertions**. Android Gradle compilation, instrumented tests, and on-device migration tests are not yet verified.

Passwords remain in plaintext, inventory is not scoped per user, and this local history is not tamper-proof. The app is an educational project, not production-ready.

## Source and narrative

[Original Android Inventory Manager repository](https://github.com/Its-ya-boi-CP/Mobile_Development-). The enhanced project ZIP and finalized Word narrative are in the local final submission package awaiting upload.

## Full enhancement narrative

[Read the complete Enhancement Three narrative](assets/narratives/enhancement-three.html). The separate Word copy is in the final submission ZIP.
