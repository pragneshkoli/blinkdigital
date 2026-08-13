# Appraisal Validation — QA & Pre-Production Testing Guide

## 1. Overview for QA Testers

This document is the official testing protocol for the **Appraisal Validation System**. 

Before promoting this feature to production, QA testers must verify each scenario listed below across both **Android** and **iOS** devices in **Online Mode**, **Offline Mode**, **Pickup Stage**, and **Dropoff Stage**.

---

## 2. Pre-requisites & Testing Environments

1. **Build Setup**: Install the latest build of `gemini_drivers_app`.
2. **Offline Testing**: Toggle Device Airplane Mode ON to verify offline local file validation.
3. **Firebase Remote Config Access**: Ensure access to Firebase Console to test the `enable_appraisal_validation` kill-switch.

---

## 3. QA Master Test Matrix

| # | Task / Feature | Test Scenario / Driver Action | Expected Result | Expected Error Message / Behavior | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **TC-01** | **Number Plate** | Driver scans number plate photo OR enters plate manually | **PASS** | Allows screen progression | [ ] |
| **TC-02** | **Number Plate** | Driver provides skip reason (e.g., "Dirty plate") | **PASS** | Allows screen progression | [ ] |
| **TC-03** | **Number Plate** | Driver enters only spaces/whitespace or leaves all fields empty | **BLOCKED** | `"Number plate photo, typed plate, or skip reason must be provided."` | [ ] |
| **TC-04** | **Chassis (VIN)** | Driver takes VIN photo OR types VIN number | **PASS** | Allows screen progression | [ ] |
| **TC-05** | **Chassis (VIN)** | Driver leaves VIN photo and text empty or enters spaces | **BLOCKED** | `"Chassis Number photo or typed VIN entry must be provided."` | [ ] |
| **TC-06** | **Warning Light** | Driver toggles lights **OFF** | **PASS** | Photo skipped; marked complete | [ ] |
| **TC-07** | **Warning Light** | Driver toggles lights **ON** and takes dashboard photo | **PASS** | Allows screen progression | [ ] |
| **TC-08** | **Warning Light** | Driver toggles lights **ON** but takes **NO photo** | **BLOCKED** | `"Warning lights are toggled ON, but no photo has been provided."` | [ ] |
| **TC-09** | **Warning Light** | Driver leaves toggle unanswered/null | **BLOCKED** | `"Warning Light status has not been answered."` | [ ] |
| **TC-10** | **Parcel Shelf** | Driver takes parcel shelf area photo | **PASS** | Allows screen progression | [ ] |
| **TC-11** | **Parcel Shelf** | Driver marks task complete without taking a photo | **BLOCKED** | `"Parcel Shelf is marked complete, but no photo proof exists."` | [ ] |
| **TC-12** | **Spare Wheel** | Answers all questions AND takes spare wheel area photo | **PASS** | Allows screen progression | [ ] |
| **TC-13** | **Spare Wheel** | Answers questions but leaves photo missing | **BLOCKED** | `"Spare Wheel is marked complete, but no photo proof exists."` | [ ] |
| **TC-14** | **Inflation Kit** | Answers all questions AND takes inflation kit area photo | **PASS** | Allows screen progression | [ ] |
| **TC-15** | **Inflation Kit** | Answers questions but leaves photo missing | **BLOCKED** | `"Inflation Kit is marked complete, but no photo proof exists."` | [ ] |
| **TC-16** | **Interior Front** | Takes interior front photo (if cable=NO) | **PASS** | Allows screen progression | [ ] |
| **TC-17** | **Interior Front** | Cable confirmed YES + takes cable photo | **PASS** | Allows screen progression | [ ] |
| **TC-18** | **Interior Front** | Cable confirmed YES but **NO cable photo** taken | **BLOCKED** | `"Interior Front is marked complete, but no photo proof exists."` | [ ] |
| **TC-19** | **Interior Back** | Takes interior rear photo | **PASS** | Allows screen progression | [ ] |
| **TC-20** | **Interior Back** | Leaves interior rear photo missing | **BLOCKED** | `"Interior Back is marked complete, but no photo proof exists."` | [ ] |
| **TC-21** | **Keys** | Enters key count > 0 (e.g. `2`) OR takes key photo | **PASS** | Allows screen progression | [ ] |
| **TC-22** | **Keys** | Enters key count = `0` or leaves text blank with no photo | **BLOCKED** | `"Valid number of keys (greater than zero) or a key photo must be provided."` | [ ] |
| **TC-23** | **Petrol & Mileage** | Enters petrol level % and mileage reading (e.g., `45000`) | **PASS** | Allows screen progression | [ ] |
| **TC-24** | **Petrol & Mileage** | Leaves mileage or petrol reading blank with no dashboard photo | **BLOCKED** | `"Valid petrol level and mileage readings or photos must be provided."` | [ ] |
| **TC-25** | **Paperwork** | Confirms Service Book, Hand Book, and V5 document | **PASS** | Allows screen progression | [ ] |
| **TC-26** | **Paperwork** | Service Book left unanswered | **BLOCKED** | `"Service Book status has not been confirmed."` | [ ] |
| **TC-27** | **Paperwork** | Hand Book left unanswered | **BLOCKED** | `"Hand Book status has not been confirmed."` | [ ] |
| **TC-28** | **Paperwork** | V5 Document left unanswered | **BLOCKED** | `"V5 Registration Document status has not been confirmed."` | [ ] |
| **TC-29** | **Signature** | Customer signs canvas OR driver enters customer name | **PASS** | Allows screen progression | [ ] |
| **TC-30** | **Signature** | Leaves signature canvas blank and customer name empty | **BLOCKED** | `"Customer signature image or customer name must be provided."` | [ ] |
| **TC-31** | **Gemini ID** *(Gemini App Only)* | Driver takes ID photo OR enters Gemini ID number | **PASS** | Allows screen progression | [ ] |
| **TC-32** | **Gemini ID** *(Gemini App Only)* | Driver leaves ID photo and ID text empty | **BLOCKED** | `"Gemini ID photo or ID number entry must be provided."` | [ ] |

---

## 4. Edge Cases & Resilience Test Scenarios

| # | Edge Case Scenario | Tester Instructions | Expected Behavior | Status |
| :--- | :--- | :--- | :--- | :---: |
| **EC-01** | **Offline Mode (Airplane Mode)** | Turn Airplane Mode ON. Complete appraisal with local photos. Tap "Continue". | **PASS**. Local files stored on physical device disk (`File.existsSync()`) are accepted as valid evidence. | [ ] |
| **EC-02** | **Dropoff Pickup Safety Re-Check** | Complete Pickup. At Dropoff stage, delete a Pickup photo from local gallery. Tap "Continue Dropoff". | **BLOCKED**. Engine re-checks Pickup data during Dropoff and highlights missing Pickup item. | [ ] |
| **EC-03** | **Home Screen Job Re-Open** | Complete Pickup. Force-close app, clear app cache, re-open app. Tap in-progress job on Home Screen. | App detects corrupted/lost local appraisal data, automatically reverts job status to `in_progress`, and directs driver to complete missing items. | [ ] |
| **EC-04** | **Remote Config Kill-Switch** | Set `enable_appraisal_validation = false` in Firebase Console. Attempt to continue with missing data. | **FORCE PASS**. Validation engine bypasses all checks globally, allowing drivers to proceed without lockouts. | [ ] |
| **EC-05** | **Fail-Open Exception Guard** | Trigger unexpected code exception / corrupted payload. | **FAIL-OPEN PASS**. Error is logged to Bugsnag, but validation defaults to PASS so driver is NOT stranded. | [ ] |

---

## 5. QA Pre-Production Sign-Off

- [ ] All 32 Master Matrix scenarios verified on Android
- [ ] All 32 Master Matrix scenarios verified on iOS
- [ ] Offline Mode (EC-01) verified
- [ ] Dropoff Safety Re-check (EC-02) verified
- [ ] Home Screen Re-open Revert (EC-03) verified
- [ ] Remote Config Kill-Switch (EC-04) verified
- [ ] Fail-Open Exception Guard (EC-05) verified

**QA Lead Sign-off**: ___________________________   **Date**: _______________
