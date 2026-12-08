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

## Download code and narrative

- [Original source (.zip)](CS499_Original_Inventory_Manager.zip)
- [Enhancement One source (.zip)](CS499_Enhancement_One_Design.zip)
- [Enhancement One Word narrative (.docx)](CS499_Enhancement_One_Software_Design_Narrative.docx)
- [Read the full narrative online](assets/narratives/enhancement-one.html)

[Original mobile development repository](https://github.com/Its-ya-boi-CP/Mobile_Development-).
