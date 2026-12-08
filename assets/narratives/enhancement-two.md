---
layout: default
title: Enhancement Two: Algorithms and Data Structures
---

[Home](../../) · [Software Engineering](../../software-design.html) · [Algorithms](../../algorithms.html) · [Databases](../../databases.html)

---

> **Source:** CS 499 narrative document. This accessible web version is provided alongside the original Word version in the final submission package. Review the first-person statements against actual work before submitting.

CS 499 / COMPUTER SCIENCE CAPSTONE


Enhancement Two: Algorithms and Data Structures
CS 499 | Milestone Three | Android Inventory Manager

Narrative working draft — review and revise to reflect your own work and testing.

1. Artifact Description and Origin
The artifact I selected is an Android Inventory Management application originally created for CS
360: Mobile Architecture and Programming in 2026. It is a Java-based Android Studio project that
stores inventory records in SQLite. The original application supports account access, adding and
removing products, adjusting quantities, low-stock warnings, and SMS notification settings.

I continued developing this project during CS 499. The first enhancement improved its software
design by introducing an InventoryRepository interface, an InventoryService for validation and
business rules, an InventorySummary class, and a separate SmsNotifier component.
Enhancement Two builds on that version rather than replacing it. It concentrates on how
inventory data is searched, filtered, sorted, and evaluated.

2. Why This Artifact Belongs in My ePortfolio
I selected this artifact because it demonstrates the progression from a functional mobile
application to a more organized program that can be evaluated with algorithmic evidence. The
project is also relevant to my goal of becoming a Software Development Engineer in Test (SDET).
Understanding how data travels from storage into an application, and how to verify the accuracy
and efficiency of that process, is valuable for both software development and test automation.

Previously, inventory records were retrieved in alphabetical order from SQLite and displayed as
a complete list. The new enhancement introduces an InventorySearchEngine class, separate
from Android interface code, with a sorted name index. This allows the app to perform case-
insensitive prefix searches, filter results by stock status, and sort matched records without
querying the database for every keystroke. A search field, stock-filter dropdown, sort dropdown,
and matching-item count were added to the inventory screen. After an item is added, updated, or
deleted, the application rebuilds the cached index from its refreshed database snapshot.

The search deliberately matches the beginning of an item name. For example, “lap” can match
“Laptop” and “Laptop Charger,” but “top” does not match “Laptop.” I made this distinction
explicit in the interface so the algorithm’s behavior is predictable. Low-stock filtering shows
positive quantities at or below each item’s threshold; out-of-stock filtering shows zero-quantity
items separately.

3. Algorithm Selection, Trade-offs, and Evidence
The core algorithm keeps a copy of the items sorted by lowercase name. Binary search finds the
lower bound for the search prefix, after which the program walks forward only while names
continue to match. I retained a linear-search implementation with the same prefix and filter

                                                                                Enhancement Two | Page 1


                                                                       CS 499 / COMPUTER SCIENCE CAPSTONE


rules as a baseline for comparison. Both return the same records in the same order for
equivalent inputs.

 Operation                            Time complexity                    Trade-off / meaning
                                                                         Rebuilt after inventory changes; uses
 Build name index                     O(n log n)
                                                                         O(n) additional space.
                                                                         k = number of prefix matches before
 Indexed prefix search                O(log n + k)
                                                                         result sorting.
                                                                         Scans the full snapshot, even for
 Linear prefix search                 O(n)
                                                                         narrow queries.
                                                                         r = filtered results; name A–Z retains
 Optional result sorting              O(r log r)
                                                                         index order.

The sorted index has an upfront build cost and requires more memory, so it is not automatically
the best choice for very small lists or infrequent searches. Its advantage is repeated, narrow
prefix searching against an unchanged snapshot. Sorting by quantity also adds work after the
search. These considerations show that an algorithm should be judged by the actual usage
pattern rather than only its Big O notation.

4. Verification and Testing
The independent Java verification checks passed 65 assertions. The checks cover case-insensitive
prefix matching, blank searches, nonmatching queries, low-stock and out-of-stock filters,
ordering, invalid input, empty inventory, snapshot refresh behavior, and equivalence between
indexed and linear searches. I also included a JUnit test class with 12 test methods for use inside
Android Studio. All 16 XML resource or manifest files parsed successfully in the available
environment.

A small search-only timing sample was collected using an independent Java runner. It excluded
index construction and was not performed on an Android device. The measured values below
are single sample results in nanoseconds per query, not a claim of a universal speedup:

 Products                  Query prefix                 Indexed (ns)               Linear (ns)
 100                       Item0000                     2,588                      10,626
 1,000                     Item001                      12,156                     47,061
 5,000                     Item040                      3,194                      151,601
The complete Android Gradle build, JUnit execution through Android Studio, and
emulator/device testing have not yet been run in the current environment. These checks must
still be completed before I can claim that the whole Android application builds and operates
correctly. The timing measurements will also need to be repeated on the development computer
or device if I use them as performance evidence in the final portfolio.

                                                                                     Enhancement Two | Page 2


                                                                    CS 499 / COMPUTER SCIENCE CAPSTONE


5. Course Outcomes and Reflection
This enhancement provides evidence toward Course Outcome 3 because it involves choosing and
evaluating algorithmic approaches, comparing their time costs, and considering performance
and memory trade-offs. It also supports Outcome 4 through the implementation of reusable Java
components, Android interface integration, and automated checks. Documenting the design and
results supports Outcome 2. I still plan to demonstrate stronger evidence for collaboration
(Outcome 1) and secure data handling (Outcome 5) through other portfolio materials and later
improvements; this enhancement alone does not fully satisfy them.

One important design challenge was keeping searching independent of the Android screen and
SQLite calls. By isolating the algorithm in a plain Java class, I made it easier to test the logic
without running the entire app. Another challenge was deciding how to define “low stock” when
an item has a quantity of zero. I kept zero-quantity items in their own out-of-stock filter while
preserving the original dashboard summary and warnings. I also had to account for the fact that
a cached index becomes outdated when inventory data changes, so it must be refreshed after
updates.

The broader lesson from this enhancement is that writing an algorithm is only part of the job. Its
behavior needs to be specified, edge cases tested, performance claims measured carefully, and
trade-offs explained. Those are the same habits I want to develop for an SDET role:
understanding how software works internally, discovering incorrect behavior, and building
repeatable tests that help teams deliver reliable applications.

Remaining work includes running the full Android build and UI tests, reviewing results with my
instructor, and addressing later database and security enhancements. The original application
still has unresolved plaintext-password storage and does not separate inventory data by user;
this algorithms milestone does not claim to fix either issue.

                                                                                 Enhancement Two | Page 3
