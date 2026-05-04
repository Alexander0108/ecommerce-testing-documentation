# QA Analysis: Raven.gg E-commerce Platform

## 📋 Project Overview

This repository contains comprehensive quality assurance documentation for the **Raven.gg** online store. The objective of this project was to design a robust testing strategy and identify critical functional and UI/UX defects to ensure a seamless user experience.

## 📑 Contents

- **Test Checklists:** Detailed scenarios for core modules, including User Registration & Authorization, Custom Product Builder, and Cart/Checkout functionality.
- **Testing Strategy:** A structured 4-week pre-release roadmap covering Smoke, Functional, Regression, Performance, and Exploratory testing phases.
- **Post-release QA Process:** Production Smoke Testing, Data Integrity Checks, Error Monitoring (Sentry/Loggly), and Hotfix Readiness procedures.
- **Hotfix Verification:** A systematic process for validating urgent fixes (e.g., Quantity Selector issue) while maintaining regression stability.
- **Optimal Test Coverage Rationale:** Risk-Based Testing strategy focused on the Critical Path and high-impact business features.
- **Bug Reports:** Professionally documented functional and UI/UX issues, complete with reproduction steps, expected outcomes, and severity levels.
  - `BR-001` — Trackpad navigation gestures (swipe back) fail on Custom Builder page _(Major / High)_
  - `BR-002` — Broken layout scaling and oversized elements on Samsung Galaxy S8+/S20 Ultra _(Medium / Medium)_

## 🛠 Tools & Environment

- **Devices:** MacBook Air M2, Samsung Galaxy S20 Ultra / S8+ (Android Emulators via Chrome DevTools).
- **OS:** macOS Tahoe 26.3.1
- **Browsers:** Google Chrome (v147.0.7727.138), Safari (v26.4).
- **URL:** [https://raven.gg/](https://raven.gg/)
- **Documentation:** Google Docs / PDF.

## 📄 Documentation

The full QA report is available in PDF format: [QA_Testing_Documentation_RavenGG.pdf](./QA_Testing_Documentation_RavenGG.pdf)

---

_Developed with a focus on precision, reliability, and superior user experience._
