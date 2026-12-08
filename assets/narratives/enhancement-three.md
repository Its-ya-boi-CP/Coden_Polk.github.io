---
layout: default
title: Enhancement Three: Databases
---

[Home](../../) · [Software Engineering](../../software-design.html) · [Algorithms](../../algorithms.html) · [Databases](../../databases.html)

---

> **Source:** CS 499 narrative document. This accessible web version is provided alongside the original Word version in the final submission package. Review the first-person statements against actual work before submitting.

Enhancement Three: Databases

           Coden Polk
Southern New Hampshire University
CS 499: Computer Science Capstone
      Professor Jeff Sanford
        December 6, 2026

                                    Enhancement Three: Databases1


1. Artifact description and origin
The artifact selected for this enhancement is the Android Inventory Manager created for CS 360:
Mobile Architecture and Programming at Southern New Hampshire University, before the CS 499
capstone. The original application was written in Java and uses a local SQLite database to store
inventory records and user accounts. Its basic features allow users to add products, view
inventory quantities, adjust stock, delete items, and receive optional low-stock notifications.

Earlier capstone milestones improved the application’s software architecture and introduced
searching and filtering. This third enhancement builds on that same project, so the ePortfolio can
show a continuous progression from the original version through software design, algorithms,
and database management.

2. Why I selected this artifact and how it was improved
I selected the Inventory Manager because its database is central to the application’s behavior.
Although the earlier version could store a current quantity, it could not explain how that value
changed over time. Recording inventory activity adds practical value and provides an
opportunity to demonstrate relational schema design, database migration, transactions,
constraints, and retrieval queries.

Database schema and migration. The database version was increased from 1 to 2. A new
inventory_history table stores the original item identifier, item-name snapshot, action type
(CREATED, UPDATED, DELETED), previous and new quantities, and the event timestamp. Indexes
support retrieving recent changes and locating events by item. The onUpgrade method creates
the new table and indexes without dropping existing users or inventory records. Earlier activity
is not backfilled, since a reliable previous history does not exist.

Atomic inventory operations. Adding an item now inserts both the item and its initial history
record within one SQLite transaction. Changing a quantity records the before-and-after values in
the same transaction as the inventory update. Deleting a product records its final state before
removing it. If any required step fails, the transaction is not marked successful, so it is rolled
back. Quantity updates that do not change the value are not logged as separate events.

Preserving useful history. The history table includes a foreign key referencing active inventory
items with ON DELETE SET NULL. It also keeps an immutable original item ID and name snapshot
so the history remains understandable after an item is deleted. Constraints reject invalid event
types and negative quantities in audit records. Recent history can be retrieved in newest-first
order with a limit, preventing an unlimited number of rows from being loaded on the screen.

User interface and integration. The repository and service-layer interfaces were expanded to
retrieve history records. A read-only “View Inventory History” screen was added so the database
enhancement is visible to users. The screen displays product name, event type, quantity change,
and date/time. Original searching and inventory-management features remain in the project for
regression testing.


                                                                             Enhancement Three: Databases2


3. Course outcomes and changes to my plan
This enhancement follows the database transaction-history idea described in the Module One
enhancement plan. The implementation also includes a versioned migration and preservation of
deleted-item history, which make the database design more practical than a basic change log.

     Outcome 4 — Technical techniques and tools: The enhancement applies SQLite tables,
      constraints, indexes, transactions, versioned migration, and Android database APIs to a
      functional inventory-management problem.
     Outcome 3 — Design and evaluation: The design evaluates trade-offs between maintaining a
      reliable history and adding storage and write overhead. Transactions favor accuracy and
      consistency, while bounded history queries help control reading costs.

Outcome 5 — Security mindset (partial progress): Input validation, database constraints, and
transactional integrity support data accuracy. This enhancement does not resolve the existing
application’s plaintext password storage or shared inventory data, which remain security concerns.
     Outcome 2 — Professional communication: The accompanying narrative and implementation
      notes explain the purpose, design decisions, test evidence, and limitations. Outcome 1 still
      needs further support across the complete ePortfolio and professional self-assessment.

4. Reflection on the enhancement process
The most important design lesson from this enhancement is that storing the current value of a
record is different from keeping an accurate record of changes. A reliable audit history needs to
preserve both the original state and the updated state, including the order in which those changes
occurred. That requirement affects the schema, database writes, migration, and user interface.

One design challenge was making the item update and the history insert succeed or fail together.
Without a transaction, an item might change while its history entry is missing, or the history
might claim that a failed update succeeded. Another challenge was preserving history when users
delete an item. The combination of a nullable active-item reference and a permanent snapshot
retains useful event details without leaving broken foreign-key references.

Testing also revealed an important boundary: Java model checks and SQLite schema smoke
checks can validate parts of the design, but they cannot confirm that the complete Android
application works correctly on a device. A full Android Studio Gradle build, instrumentation tests,
migration testing on a device, and manual review of the history screen remain necessary before
final ePortfolio publication.

This work connects to my goal of becoming a Software Development Engineer in Test (SDET).
Understanding how database updates can fail, what makes a history record trustworthy, and how
to test rollback behavior supports stronger backend testing and software-quality skills.

5. Verification evidence and limitations
    Check performed                                  Result or limitation


                                                                             Enhancement Three: Databases3


                                                    65 Java assertions passed; previously added
 Existing algorithm verification
                                                    search behavior preserved.

 New history model/service verification             11 Java-only assertions passed.

                                                    8 checks passed using Python SQLite against
 SQLite schema smoke checks                         extracted CREATE TABLE/INDEX statements;
                                                    these do not run Android code.

 Resource validation                                17 Android XML files parsed successfully.

                                                    DatabaseHelper compiled against minimal
 Java static compilation
                                                    Android API stubs; not a real Android build.

                                                    Not verified in this environment; Gradle
 Android Studio / emulator                          wrapper needs a distribution download and
                                                    Android tooling.

                                                    Five Android database tests written but not
 Instrumented database tests
                                                    executed here.

A full Android Gradle build, instrumented test run, migration test using existing version 1 data, and
manual history-screen review have not been completed. These limitations are distinct from the
standalone checks reported above.

                                                                            Enhancement Three: Databases4
