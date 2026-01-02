# Communitiful App Bug Report Wiki

---

## Overview

This page documents all identified bugs during testing of the Communitiful Web UI application, including Hospital and Companion modes.  
Bugs are categorized as **Closed** (resolved) or **Open / Deferred** (pending future resolution).

---

## Bug List

| # | Bug Title | Description | Status |
|---|-----------|------------|--------|
| 1 | Remove All Icons from Hospital Registration Screen | <details><summary>View Description</summary>All icons on the Hospital Registration Screen were removed to clean up the UI.</details> | Closed |
| 2 | Set Default Mode to "Hospital Mode" | <details><summary>View Description</summary>By default, the application now loads in Hospital Mode.</details> | Closed |
| 3 | "Hospital Registration" Title Should Be Removed from Get Started Page | <details><summary>View Description</summary>Title removed from Get Started page to reduce redundancy.</details> | Closed |
| 4 | Replace Favicon with Communitiful Logo | <details><summary>View Description</summary>Website favicon updated to Communitiful logo.</details> | Closed |
| 5 | Getting "Privacy error" when opening "https://communitiful.com/" | <details><summary>View Description</summary>Resolved HTTPS certificate / browser trust issue.</details> | Closed |
| 6 | Language Setting Not Applied on Patient Registration Page | <details><summary>View Description</summary>Patient registration page now respects language settings.</details> | Closed |
| 7 | Unable to complete the Patient registration via Hospital Mode | <details><summary>View Description</summary>Bug fixed to allow successful patient registration.</details> | Closed |
| 8 | Chatbot allows sharing mobile numbers in unrecognized formats despite privacy restriction | <details><summary>View Description</summary>Chatbot input now validates mobile numbers to comply with privacy rules.</details> | Closed |
| 9 | Hospital registration form allows submitting without mandatory location fetch | <details><summary>View Description</summary>Form now requires location fetch before submission.</details> | Closed |
| 10 | Asterisks placed inconsistently on form fields of Hospital registration page | <details><summary>View Description</summary>Standardized mandatory field asterisks across all form fields.</details> | Closed |
| 11 | Getting "No registration found for this number. Please contact hospital staff to register." | <details><summary>View Description</summary>Fixed lookup logic to correctly identify registered patients.</details> | Closed |
| 12 | Getting "Error contacting server. Please try again." while companion verification | <details><summary>View Description</summary>Fixed server connectivity and API response handling.</details> | Closed |
| 13 | Unnecessary Dot(.) in the get started page | <details><summary>View Description</summary>Dot removed to improve page cleanliness.</details> | Closed |
| 14 | Replace Companion’s Location Field with Auto-Detected Location (Default: Greenwich) | <details><summary>View Description</summary>Location field auto-detects and defaults to Greenwich.</details> | Closed |
| 15 | Remove "Required" and "Optional" Labels from Hospital Registration Form | <details><summary>View Description</summary>Labels removed to reduce visual clutter and confusion.</details> | Closed |
| 16 | Duplicate User Accounts When Logging in With Same Number | <details><summary>View Description</summary>Deferred bug; causes multiple accounts to appear for the same phone number.</details> |  Deferred |
| 17 | Mobile number field incorrectly validates numbers for multiple country codes | <details><summary>View Description</summary>Deferred bug; multi-country mobile numbers not validated correctly.</details> |  Deferred |

---

## Summary

- ✅ **Closed Bugs:** 15  
- ⚠️ **Open / Deferred Bugs:** 2  

All closed bugs have been resolved and verified. Deferred bugs remain open for future resolution.

---
