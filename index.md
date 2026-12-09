---
layout: default
title: Professional Self-Assessment
---

[Home / Self-Assessment](./) · [Code Review](code-review.html) · [Software Engineering](software-design.html) · [Algorithms](algorithms.html) · [Databases](databases.html)

---

# Professional Self-Assessment

**Coden Polk**  

**Computer Science — Software Engineering concentration | Southern New Hampshire University**  

**Career goal: Software Development Engineer in Test (SDET); interests in backend and full-stack development**

## Professional direction

I began my computer science program at SNHU on October 27, 2025. At first, I focused mainly on writing code and building applications that worked. My coursework has made me more interested in how software is structured, how defects happen, and how developers can prove that a change works. That shift helped me focus my career goal on becoming a Software Development Engineer in Test (SDET).

I enjoy backend programming because it involves business logic, data, and the connections between components. I also want to strengthen my full-stack knowledge through continued work on a storage application. Understanding how an entire system is built gives me a better foundation for finding bugs and designing effective tests.

## Skills and evidence from the program

My coursework has given me experience with Java, Python, C++, SQL, object-oriented design, algorithms, testing, and GitHub. A working feature is only part of successful software: it should also be maintainable, testable, and secure. For this capstone, I used my CS 360 Android Inventory Manager across all three required enhancement categories, so readers can compare the original project with successive improvements.

## Five CS 499 course outcomes

**1. Collaboration and decision-making.** Through code-review planning, documenting design choices, and responding to instructor feedback, I have practiced explaining trade-offs so that other people can evaluate my work. I still want more hands-on experience with professional teams and peer review; the portfolio does not claim industry team experience.

**2. Professional communication.** My code review and enhancement narratives explain the problem, proposed solution, evidence, and remaining limitations. Instructor feedback on a missing Milestone Two narrative also showed me that complete documentation is part of professional delivery, not an optional extra.

**3. Designing and evaluating computing solutions.** Enhancement Two adds a sorted product-name index and a binary-search-based prefix lookup, with a linear-search baseline. It also shows the cost of rebuilding the index and storing extra data. Standalone Java verification passed 65 algorithm assertions, but a full Android device test remains unverified.

**4. Applying computing tools and techniques.** Enhancement One separates repository access, service-layer validation, inventory summaries, and SMS notifications. Enhancement Three extends SQLite with change-history records, indexes, versioned migration, and atomic transactions. Together these demonstrate Java application design, algorithms, database techniques, and testing.

**5. Security mindset.** Input validation and database constraints help protect data integrity, while transactions reduce the risk of incomplete updates. The original app still stores passwords in plaintext and does not isolate users' inventory. I recognize these as serious limitations; the project must not be used with real credentials or sensitive records.

## Verification and limitations

Independent checks passed **65 search-algorithm assertions**, **11 history-model/service assertions**, and **8 Python SQLite schema-and-transaction checks**. These results do not prove an Android Studio build, emulator run, or on-device database migration worked. Full Android testing remains necessary.

## Looking ahead

This portfolio documents a progression from a basic inventory application to software with clearer design boundaries, a reusable search engine, and more informative database records. The work strengthens my interest in SDET roles, where both understanding software internals and providing repeatable test evidence are important. My next goals include test automation, integration testing, secure authentication, and additional full-stack projects.

## Explore the work

- [Original Android Inventory Manager repository](https://github.com/Its-ya-boi-CP/Mobile_Development-)

- [Code Review](code-review.html) — [watch the recorded code review on YouTube](https://youtu.be/nvImzDI-7Qk).

- [Enhancement One: Software Design and Engineering](software-design.html)

- [Enhancement Two: Algorithms and Data Structures](algorithms.html)

- [Enhancement Three: Databases](databases.html)

## Download the original and enhanced artifacts

- [Original Android Inventory Manager source (.zip)](CS499_Original_Inventory_Manager.zip)
- [Enhancement One — Software Engineering source (.zip)](CS499_Enhancement_One_Design.zip)
- [Enhancement One narrative (.docx)](CS499_Enhancement_One_Software_Design_Narrative.docx)
- [Enhancement Two — Algorithms source (.zip)](CS499_Enhancement_Two_Algorithms.zip)
- [Enhancement Two narrative (.docx)](CS499_Enhancement_Two_Algorithms_Narrative.docx)
- [Enhancement Three — Databases source (.zip)](CS499_Enhancement_Three_Databases.zip)
- [Enhancement Three narrative (.docx)](CS499_Milestone_Four_Enhancement_Three_Narrative_Final.docx)
- [Professional self-assessment (.docx)](CS499_Professional_Self_Assessment.docx)

**Remaining:** Verify the Android Studio build and emulator tests, and confirm the portfolio links and final submission requirements.

[Read the full professional self-assessment](assets/narratives/professional-self-assessment.html).

## Verification report

[Read the final Android Inventory Manager testing report](CS499_Final_Inventory_Manager_Test_Report.html). The report documents **84 passed standalone checks** (65 algorithm assertions, 11 history checks, and 8 SQLite checks), plus source/resource validation. **A complete Android Studio build, emulator run, and on-device migration test remain unverified**.
