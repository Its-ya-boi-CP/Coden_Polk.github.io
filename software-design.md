---
layout: default
title: Enhancement One — Software Engineering
---

[Home / Self-Assessment](./) · [Code Review](code-review.html) · [Software Engineering](software-design.html) · [Algorithms](algorithms.html) · [Databases](databases.html)

---

# Enhancement One: Software Design and Engineering

**Origin:** Android Inventory Manager, CS 360. **Primary course outcomes:** 3 and 4; also supports 2 and partial evidence toward 5.

## Why this artifact?

I selected the original Java/SQLite inventory app because it already had functioning screens but needed clearer separation of responsibilities. Improving its design also supports my goal of becoming an SDET: smaller, well-defined components are easier to verify and debug.

## Enhancements

- **InventoryRepository:** a contract for creating, retrieving, updating, and deleting inventory records, with SQLite operations handled by DatabaseHelper.

- **InventoryService:** centralized input checking, quantity parsing, and business rules.

- **InventorySummary:** product count, total units, and low-stock calculations.

- **SmsNotifier:** notification concerns separated from inventory operations.

- **InventoryServiceTest:** eight JUnit test methods using a fake repository for business-logic testing.

## Design trade-offs and reflection

Additional classes and interfaces add complexity, but they help identify which part of the application owns a rule. They also allow tests of service logic without requiring the Android interface. Independent Java compilation and smoke tests were reported successful in the milestone package; the full Android Studio build was not verified.

The enhancement did not fix plaintext passwords or the absence of user-specific inventory. Those remain important security concerns.

## Source and narrative

[Original Android Inventory Manager repository](https://github.com/Its-ya-boi-CP/Mobile_Development-). The enhanced source ZIP and Word narrative are included in the local final submission package and still need to be uploaded under this site's assets folder.

## Full enhancement narrative

[Read the complete Enhancement One narrative](assets/narratives/enhancement-one.html). The separate Word copy is in the final submission ZIP.
