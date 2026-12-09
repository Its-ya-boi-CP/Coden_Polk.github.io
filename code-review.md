---
layout: default
title: Code Review
---

[Home / Self-Assessment](./) · [Code Review](code-review.html) · [Software Engineering](software-design.html) · [Algorithms](algorithms.html) · [Databases](databases.html)

---

# Code Review

**Original project:** Android Inventory Manager from CS 360, developed with Java and SQLite.

The code review described the existing app, identified areas that could be improved, and presented an enhancement plan spanning software design, algorithms, and database integrity.

## Existing functionality

Account access, inventory item creation, quantity adjustments, deleting products, and optional low-stock SMS notifications.

## Areas for improvement

- Screen code was responsible for too much validation and data work.

- Inventory listing lacked a reusable, testable prefix-search engine.

- The database stored current item quantities but not historical adjustments.

- Plaintext password storage and inventory shared between accounts raised unresolved security concerns.

## Planned enhancements

1. Introduce a repository interface, a service layer, summary calculations, and an isolated notifier.

2. Build indexed inventory searching, stock filtering, sorting, and comparative algorithm checks.

3. Introduce a versioned SQLite history schema, transactions, and a history-viewing screen.

## Required code-review recording

[**Watch my CS 499 Code Review — Android Inventory Manager (YouTube)**](https://youtu.be/nvImzDI-7Qk)

This is my original code-review recording, created before completing the three capstone enhancements. It walks through the starting application and the improvements planned for the ePortfolio.

[Original Android Inventory Manager repository](https://github.com/Its-ya-boi-CP/Mobile_Development-)