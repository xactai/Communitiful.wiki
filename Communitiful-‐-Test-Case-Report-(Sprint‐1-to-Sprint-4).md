# Communitiful App Test Scenarios Wiki

---

## Table of Contents

1. [Landing Screen Scenarios](#landing-screen-scenarios)
2. ["What is this?" Information Screen](#what-is-this-information-screen)
3. [Privacy & Terms Screen](#privacy--terms-screen)
4. [Hospital Mode — Companion Registration](#hospital-mode-—-companion-registration)
5. [Companion Login & Location](#companion-login--location)
6. [Important Information Screen](#important-information-screen)
7. [Anonymous Identity (Step-3)](#anonymous-identity-step-3)
8. [Anonymous Group Chatroom Screen](#anonymous-group-chatroom-screen)
9. [Chatroom Rate Limiting Mechanism](#chatroom-rate-limiting-mechanism)
10. [AI Agent Auto-Reply](#ai-agent-auto-reply)

---


# Landing Screen Scenarios

---

## 1. Landing Screen Load Scenarios

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 1.1 Verify that the app launches directly into the Landing Screen. | PASS | https://github.com/xactai/Communitiful/issues/1 | Bug Raised, Fixed and closed |
| 1.2 Verify that all UI elements are visible on first load: Language selector, logo, app name, tagline, feature list, mode selector toggle, Get Started button, supporting links, footer text. | PASS | | |
| 1.3 Verify that screen loads with default English language. | PASS | | |
| 1.4 Verify that no personal information is requested on this page. | PASS | | |

---

## 2. Language Selector Scenarios

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 2.1 Verify language selector displays English and Hindi options. | PASS | | |
| 2.2 Verify switching from English → Hindi updates all on-screen text instantly. | PASS | | |
| 2.3 Verify switching from Hindi → English updates all text instantly. | PASS | | |
| 2.4 Verify language selection persists across all screens except Hospital Registration page. | PASS | https://github.com/xactai/Communitiful/issues/16 | Requirement gap |
| 2.5 Verify language symbol + arrow icon is displayed correctly. | PASS | | |
| 2.6 Verify text remains in Hindi after reload (no page refresh required). | PASS | | |
| 2.7 Verify language selector is accessible to screen readers. | PASS | | |

---

## 3. Feature List Scenarios

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 3.1 Verify the three features are displayed with correct icon + title + subtitle. | PASS | | |
| 3.2 Verify icons load correctly across device resolutions. | PASS | | |
| 3.3 Verify feature text changes according to language. | PASS | | |
| 3.4 Verify spacing and alignment remain intact across screen sizes. | PASS | | |
| 3.5 Verify icons include accessible labels. | PASS | | |

---

## 4. Mode Selection Toggle Scenarios

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 4.1 Verify Hospital Mode is selected by default. | PASS | https://github.com/xactai/Communitiful/issues/3 | Bug Raised, Fixed and closed |
| 4.2 Verify user can switch between Companion Mode ↔ Hospital Mode. | PASS | | |
| 4.3 Verify only one mode remains active at a time. | PASS | | |
| 4.4 Verify selected mode is visually highlighted. | PASS | | |
| 4.5 Verify selected mode persists until user changes manually. | PASS | | |

---

## 5. Get Started Button Scenarios

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 5.1 Verify Get Started button is visible and enabled on page load. | PASS | | |
| 5.2 Verify tap / click visual feedback. | PASS | https://github.com/xactai/Communitiful/issues/7 | Bug Raised, Fixed and closed |
| 5.3 Companion Mode → opens Location Scan flow. | PASS | | |
| 5.3 Hospital Mode → opens Registration Form. | PASS | | |
| 5.4 Verify routing works correctly in English & Hindi. | PASS | | |
| 5.5 Verify next screen retains selected language (Hospital screen always English). | PASS | | |

---

## 6. Supporting Link Scenarios

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 6.1 Verify “What is this?” opens the correct informational page. | PASS | | |
| 6.2 Verify “Privacy & Terms” opens the privacy page. | PASS | | |
| 6.3 Verify “Visit our website” opens communitiful.com in default browser. | PASS | https://github.com/xactai/Communitiful/issues/19 | Bug Raised, Fixed and closed |
| 6.4 Verify link text updates based on selected language. | PASS | | |

---

## 7. Privacy & Data Handling Scenarios

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 7.1 Verify no personal data is collected on this page. | PASS | | |
| 7.2 Verify no location permissions are triggered. | PASS | | |
| 7.3 Verify no network calls occur except static resources (icons, fonts). | PASS | | |

---

# “What is this?” Information Screen

---

## 1. Navigation & Screen Launch

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 1.1 Verify clicking “What is this?” on the Landing Screen opens the informational screen instantly. | PASS | | |
| 1.2 Verify screen loads with no delays, flickers, or broken elements. | PASS | | |
| 1.3 Verify navigating Back returns the user to the Landing Screen without losing previously selected language or mode. | PASS | | |

---

## 2. Title & Intro Text Display

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 2.1 Verify the app label “COMPANIONS ANONYMOUS” is displayed at the top. | PASS | | |
| 2.2 Verify the main heading is present: “A gentle, anonymous space for every caregiver waiting outside a ward.” | PASS | | |
| 2.3 Verify intro paragraph describing emotional safety, privacy, and hospital-waiting context is visible. | PASS | | |
| 2.4 Verify all text appears in the correct language based on the language selector state. | PASS | | |

---

## 3. Information Card Display

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 3.1 Verify all three information cards are displayed: Anonymous Sanctuary, Supportive Companions & Calming Rituals | PASS | | |
| 3.2 Verify each card shows: • Correct icon • Title • Description text | PASS | | |
| 3.3 Verify text updates properly when language is switched from the landing screen. | PASS | | |

---

## 4. Content Accuracy for Each Card

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 4.1 Anonymous Sanctuary card shows: Random avatars / nicknames explanation, Identity protection description | PASS | | |
| 4.2 Supportive Companions card shows: Moderated chat, AI safety screening, Context for caregivers | PASS | | |
| 4.3 Calming Rituals card shows: Breathing guides, Grounding prompts | PASS | | |

---

## 5. Footer Statement

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 5.1 Verify footer line is visible at the bottom of the screen: “Moderated by real-time AI safety checks, geo-fenced to your hospital, and crafted with empathy-first design.” | PASS | | |

---

## 6. Primary Navigation Buttons

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 6.1 Verify Enter Companion Space button is visible and enabled. | PASS | | |
| 6.2 Verify tapping Enter Companion Space continues the Companion Mode flow (location scan). | PASS | | |
| 6.3 Verify Back button returns the user to the Landing Screen. | PASS | | |
| 6.4 Verify both buttons support tap and keyboard activation. | PASS | | |
| 6.5 Verify the button labels update properly based on language selection. | PASS | | |

---

# Privacy & Terms Screen 

---

## 1. Screen Navigation & Trigger

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 1.1 Verify tapping "Privacy & Terms" on the Landing Screen opens the Privacy & Terms screen instantly. | PASS | | |
| 1.2 Verify Back navigation returns to the previous screen without losing Selected language & Selected mode. | PASS | | |

---

## 2. Header & Intro Text

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 2.1 Verify the title is displayed exactly as specified. | PASS | | |
| 2.2 Verify the subtext appears fully and is not truncated. | PASS | | |
| 2.3 Verify the heading and subtext update based on selected language. | PASS | | |

---

## 3. Privacy Information Cards

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 3.1 Verify three cards are displayed: No Personal IDs, Purposeful Location, Gentle Conduct. | PASS | | |
| 3.2 Verify icons, titles, and descriptions are displayed correctly for each card. | PASS | | |
| 3.3 Verify content text matches product copy. | PASS | | |
| 3.4 Verify spacing and alignment across screen sizes. | PASS | | |
| 3.5 Verify text reflects selected language. | PASS | | |

---

## 4. Footer Privacy Statements

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 4.1 Verify footer displays all three privacy statements. | PASS | | |
| 4.2 Verify footer text does not overlap UI elements. | PASS | | |
| 4.3 Verify footer text is readable in light and dark mode. | PASS | | |

---

## 5. Navigation Controls

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 5.1 Verify Back button is visible and enabled. | PASS | | |
| 5.2 Verify pressing Back returns to previous screen without refreshing state. | PASS | | |
| 5.3 Verify language switching updates content without reloading the screen. | PASS | | |

---

# Hospital Mode — Companion Registration 

---
## 1. Navigation to Registration Screen

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 1.1 Verify selecting Hospital Mode on the landing screen highlights it correctly. | PASS | | |
| 1.2 Verify tapping Get Started while Hospital Mode is selected opens the Patient Registration Screen. | PASS | | |
| 1.3 Verify navigation persists with the selected language from the landing screen — Negative, Language should always be English for Registration. | PASS | https://github.com/xactai/Communitiful/issues/16 | Requirement gap |

---

## 2. Patient Details — Auto-Fill Behavior

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 2.1 Verify the Patient Details section loads automatically when the screen opens. | PASS | | |
| 2.2 Verify the following fields are pre-filled from hospital system or previous data: |  |  |  |
| • Patient Name | PASS | | |
| • Patient Mobile Number | PASS | | |
| • Purpose of Visit | PASS | | |
| 2.3 Verify Location remains empty until the user taps Fetch Location. | PASS | | |
| 2.4 Verify pre-filled data is editable. | PASS | | |
| 2.5 Verify pre-filled fields retain values during scrolling, add companion, or navigation back/forth. | PASS | | |

---

## 3. Companion Details — Input Fields

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 3.1 Verify default companion section contains fields: |  |  |  |
| • Companion Name | PASS | | |
| • Relationship to Patient | PASS | | |
| • Mobile Number | PASS | | |
| • Location field + Fetch Location button | PASS | | |
| 3.2 Verify the Add Another Companion button is visible. | PASS | | |
| 3.3 Verify adding a companion creates a new set of fields with same structure. | PASS | https://github.com/xactai/Communitiful/issues/4 | |
| 3.4 Verify multiple companions can be added dynamically without UI breakage. | PASS | | |
| 3.5 Verify removing companions is handled by remove button. | PASS | | |

---

## 4. Location Fetch Behavior

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 4.1 Verify tapping Fetch Location triggers system default hospital coordinates (mocked). | PASS | https://github.com/xactai/Communitiful/issues/6 | |
| 4.2 Verify location is mocked by default as of now. | PASS | | |
| 4.3 Verify location fetch works independently for each companion row. | PASS | | |
| 4.4 Verify location fetch does not request GPS permission (requirement: default location only). | PASS | | |
| 4.5 Verify user cannot submit form without fetching at least one companion location (if required). | PASS | https://github.com/xactai/Communitiful/issues/11 | |

---

## 5. Form Validation

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 5.1 Verify required fields are marked or indicated. | PASS | https://github.com/xactai/Communitiful/issues/10 | |
| 5.2 Verify form cannot be submitted until all required patient and companion fields are completed. | PASS | | |
| 5.3 Verify error messages appear for missing fields. | PASS | | |
| 5.4 Verify invalid phone number formats are rejected. | DEFERRED | https://github.com/xactai/Communitiful/issues/12 | Bug raised — reverted by Dev, will be fixed later |
| 5.5 Verify validation works for each dynamically added companion. | PASS | | |

---

## 6. Submitting Registration

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 6.1 Verify tapping Submit Registration triggers form validation. | PASS | https://github.com/xactai/Communitiful/issues/15 | |
| 6.2 Verify patient + companion data is submitted successfully. | PASS | https://github.com/xactai/Communitiful/issues/5 | |
| 6.3 Verify submission does not clear values until result is shown. | PASS | | |
| 6.4 Verify confirmation toast appears: "Registration Complete — Sign in with Companion Mode to chat and relax". | PASS | | |
| 6.5 Verify toast disappears automatically after expected duration. | PASS | | |

---

## 7. QR Scan Screen Behavior

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 7.1 Verify after submission, user is redirected to QR Code Screen. | PASS | | |
| 7.2 Verify first state displays: "Scanning QR code..." with animation. | PASS | | |
| 7.3 Verify after scan completes, screen updates to: "QR code scanned successfully". | PASS | | |
| 7.4 Verify no errors occur during scanning to success transition. | PASS | | |
| 7.5 Verify success screen remains briefly and returns to Landing Page. | PASS | | |

---

# Companion Login & Location

---

## 1. Navigation From Landing → Companion Mode

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 1.1 Verify selecting Companion Mode on the landing page highlights it correctly. | PASS | | |
| 1.2 Verify tapping Get Started (or Companion Mode entry point) navigates to the Location Verification screen. | PASS | | |
| 1.3 Verify selected language persists to this screen (if multilingual). | PASS | | |

---

## 2. Location Verification — Initial State

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 2.1 Verify the Location Verification screen loads instantly after Companion Mode selection. | PASS | | |
| 2.2 Verify the app triggers GPS permission or uses existing permission according to platform rules. | PASS | | |
| 2.3 Verify the system attempts to fetch: | | | |
| • User’s current latitude/longitude (As of now mocked) | PASS | | |
| • Hospital’s stored geofence radius (As of now mocked) | PASS | | |
| 2.4 Verify loading state/indicator shows during location check. | PASS | | |

---

## 3. Location Check — Outside Geofence

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 3.1 Simulate a location outside the hospital geofence. | PASS | | |
| 3.2 Verify system displays failure message: “Location check failed — You must be inside the hospital to join.” | NOT IN SCOPE | | Currently mocked and Geo fencing not yet started |
| 3.3 Verify Retry CTA is visible and enabled. | NOT IN SCOPE | | Currently mocked and Geo fencing not yet started |
| 3.4 Verify tapping Retry re-runs the location check. | NOT IN SCOPE | | Currently mocked and Geo fencing not yet started |
| 3.5 Verify repeated failures keep showing the same failure state without breaking the flow. | NOT IN SCOPE | | Currently mocked and Geo fencing not yet started |

---

## 4. Location Check — Inside Geofence

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 4.1 Simulate a location inside the hospital boundary. | NOT IN SCOPE | | |
| 4.2 Verify the system displays pass message: “Location check passed — You’re within hospital premises.” | PASS | | |
| 4.3 Verify Continue button is enabled. | PASS | | |
| 4.4 Verify clicking Continue navigates the user to the Companion Verification (Mobile Number) screen. | PASS | | |

---

## 5. Mobile Number Input — UI & Entry

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 5.1 Verify the Companion Verification screen displays: | | | |
| • Country code selector (default +91) | PASS | | |
| • Mobile number input field | PASS | | |
| • Continue button (initially disabled) | PASS | | |
| 5.2 Verify user can select another country code from the dropdown. | PASS | [Issue #8](https://github.com/xactai/Communitiful/issues/8) | Bug Raised, Fixed, Retested and closed |
| 5.3 Verify user can enter/edit mobile number. | PASS | [Issue #9](https://github.com/xactai/Communitiful/issues/9) | Bug Raised, Fixed, Retested and closed |
| 5.4 Verify input supports only numeric characters (or correct validation format). | PASS | | |

---

## 6. Number Validation Rules

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 6.1 Verify number validation triggers on input completion or on clicking Continue. | PASS | | |
| 6.2 Verify format validation (correct digit length, allowed characters). | DEFERRED | [Issue #12](https://github.com/xactai/Communitiful/issues/12) | DEV agreed to defer and can be developed in upcoming sprint. Bug Backloged on board |
| 6.3 Verify invalid formats show error states (e.g., too short, too long, non-numeric). | DEFERRED | [Issue #12](https://github.com/xactai/Communitiful/issues/12) | DEV agreed to defer and can be developed in upcoming sprint. Bug Backloged on board |
| 6.4 Verify error displays clearly below or near the input field. | PASS | | |
| 6.5 Verify Continue button remains disabled until format is valid. | PASS | | |

---

## 7. Registration Match Check

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 7.1 If the number does not exist in the records: Display error state (matches the design). | PASS | | |
| 7.2 Verify multiple invalid attempts are handled gracefully. | PASS | | |

---

## 8. Valid Number & Success Flow

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 8.1 When mobile format is correct → Continue button enables. | PASS | | |
| 8.2 When mobile number also matches hospital registration → Clicking Continue triggers the success flow. | PASS | | |
| 8.3 Verify user is redirected to the Important Information page. | PASS | | |
| 8.4 Verify state is preserved during navigation (language, mode). | PASS | | |

---

# Important Information Screen

---

## 1. Welcome Card Display & Entry Screen Load

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 1.1 Verify Step-2 Important Information screen loads immediately after Step-1 (Companion Verification). | PASS | | |
| 1.2 Verify the header “Welcome, Friend” is visible on page load. | PASS | | |
| 1.3 Verify the corresponding icon loads correctly without delay. | PASS | | |
| 1.4 Verify subtext describing the supportive community and anonymity is visible and not truncated. | PASS | | |
| 1.5 Verify selected language (if multilingual) persists on this screen. | PASS | | |

## 2. Information Tiles (3 Cards) — Visibility & UI

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 2.1 Verify three information tiles are displayed: Anonymous & Safe, Supportive Space, Experience Only | PASS | | |
| 2.2 Verify each tile shows an icon + title properly. | PASS | | |
| 2.3 Verify tiles are aligned consistently with the theme/design system. | PASS | | |

## 3. Information Tiles — Hover / Tooltip Behavior

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 3.1 Hover over Anonymous & Safe → verify tooltip/hover message appears. | PASS | | |
| 3.2 Hover over Supportive Space → verify tooltip/hover message appears. | PASS | | |
| 3.3 Hover over Experience Only → verify tooltip/hover message appears. | PASS | | |
| 3.4 Verify tooltips disappear on mouse-out. | PASS | | |

## 4. Behavioral Guidelines Section

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 4.1 Verify presence of all three guidelines: Be Respectful, Share Waiting, No Medical Advice | PASS | | |
| 4.2 Verify icons displayed correctly next to each guideline. | PASS | | |
| 4.3 Verify guideline text matches exact copy required. | PASS | | |

## 5. Acknowledgement Checkbox — UI & Behavior

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 5.1 Verify the acknowledgment checkbox is visible with full text: “I understand this is for sharing experiences only, not medical advice.” | PASS | | |
| 5.2 Verify checkbox is not selected by default. | PASS | | |
| 5.3 Verify Continue button is disabled when checkbox is unselected. | PASS | | |
| 5.4 Verify tapping the checkbox selects/unselects it correctly. | PASS | | |
| 5.5 Verify Continue button becomes enabled only after checkbox is checked. | PASS | | |

## 6. Continue Button Behavior & State Validation

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 6.1 Verify Continue button remains disabled until acknowledgment is checked. | PASS | | |
| 6.2 Verify Continue button shows active visual state when enabled. | PASS | | |
| 6.3 Verify clicking Continue (when enabled) navigates to Step-3 Anonymous Identity. | PASS | | |
| 6.4 Verify clicking Continue (when disabled) does nothing. | PASS | | |

## 7. Navigation to Step-3 Anonymous Identity

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 7.1 Verify successful navigation to Anonymous Identity screen after clicking Continue. | PASS | | |
| 7.2 Verify no extra prompts or popups appear during navigation. | PASS | | |
| 7.3 Verify the user cannot bypass Step-2 without checking the acknowledgment. | PASS | | |

--- 
 
# Anonymous Identity (Step-3) Screen

---

## 1. Step-3 Screen Load & Navigation

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 1.1 Verify Step-3 loads immediately after completing Step-2 (Important Information). | PASS | | |
| 1.2 Verify URL/screen route matches the Step-3 identity assignment screen. | PASS | | |
| 1.3 Verify selected language persists. | PASS | | |

## 2. Random Nickname Generation — Format & Logic

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 2.1 Verify a nickname is automatically generated on page load. | PASS | | |
| 2.2 Verify nickname format strictly follows: {Adjective}-{Noun}-{Number} | PASS | | |
| 2.3 Verify nickname is always unique within the current session. | PASS | | |
| 2.4 Verify no nickname contains: personal names, locations, dates (e.g., DOB-like patterns), phone-like patterns, medical words, political or religious wording | PASS | | |

## 3. Avatar Assignment — Random, Neutral, Non-Identifying

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 3.1 Verify avatar loads automatically on page load. | PASS | | |
| 3.2 Verify avatar is selected from the curated icon library (leaf, moon, star, wave, etc.). | PASS | | |
| 3.3 Verify no avatar includes: human faces, gendered features, age-identifying elements, cultural/religious/political symbols, hospital branding | PASS | | |
| 3.4 Verify avatar is neutral and non-identifiable. | PASS | | |

## 4. Immutability Rules — Identity Cannot Be Changed Later

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 4.1 Verify system displays the message: “Your avatar and nickname have been randomly assigned to protect your privacy. These cannot be changed once you enter the chat.” | PASS | | |
| 4.2 Verify there is no option/button for regenerating nickname. | PASS | | |
| 4.3 Verify there is no option to customize or manually edit avatar. | PASS | | |
| 4.4 After clicking Enter Chat Room → Verify identity becomes locked for entire chat session. | PASS | | |
| 4.5 Verify attempting to navigate back does not regenerate identity after entry. | PASS | | |

## 5. UI Structure & Visual Requirements

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 5.1 Verify heading displays: “Your Anonymous Identity”. | PASS | | |
| 5.2 Verify subtitle displays: “This is how you'll appear to others in the chat.” | PASS | | |
| 5.3 Verify identity card displays nickname + avatar centered. | PASS | | |
| 5.4 Verify design uses Step-3 theme styling: calming pastel colors, rounded card, soft shadow, centered layout | PASS | | |

## 6. Enter Chat Room Button — State & Behavior

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 6.1 Verify Enter Chat Room button is visible and enabled once identity loads. | PASS | | |
| 6.2 Verify user navigates to the moderated chatroom screen after clicking. | PASS | | |
| 6.3 Verify pressing the button twice does not regenerate identity. | PASS | | |

---

# Anonymous Group Chatroom Screen 

## 1. Chatroom Screen Load & Navigation

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 1.1 Verify user is navigated to Chatroom only after Step-3 (Anonymous Identity) is completed. | PASS | | |
| 1.2 Verify screen loads with correct session identity (avatar + nickname). | PASS | | |
| 1.3 Verify hospital badge and chatroom UI render without delay. | PASS | | |
| 1.4 Verify selected language persists. | PASS | | |

## 2. Header Layout — Username, Avatar, Hospital Badge

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 2.1 Verify anonymous username and avatar appear on the top-left. | PASS | | |
| 2.2 Verify username matches the Step-3 assigned nickname. | PASS | | |
| 2.3 Verify hospital badge displays: hospital name, location tag | PASS | | |
| 2.4 Verify notification icon is visible on header. | PASS | | |
| 2.5 Verify online user count displays (e.g., “1 online”). | PASS | | |
| 2.6 Verify online user count updates dynamically when others join/leave. | PASS | | |
| 2.7 Verify tapping notification icon opens notification/settings panel. | PASS | | |

## 3. System Information Banner

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 3.1 Verify the banner appears directly below the header. | PASS | | |
| 3.2 Verify banner text displays exactly: “This chat is for emotional sharing and companionship, not medical advice.” | PASS | | |
| 3.3 Verify banner spans the full width of the chat area. | PASS | | |
| 3.4 Verify banner is non-dismissible—no close button. | PASS | | |
| 3.5 Verify banner remains fixed and never scrolls out of view. | PASS | | |

## 4. Chat Message List — Types & Visual Behavior

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 4.1 User’s Own Messages | PASS | | |
| 4.1.1 Verify own messages are right-aligned. | PASS | | |
| 4.1.2 Verify own bubble uses user-designated color/style. | PASS | | |
| 4.1.3 Verify timestamp appears below or to the right. | PASS | | |
| 4.2 Other Users’ Messages | PASS | | |
| 4.2.1 Verify messages are left-aligned. | PASS | | |
| 4.2.2 Verify each message shows avatar + nickname. | PASS | | |
| 4.2.3 Verify avatar appears smaller than system persona avatars. | PASS | | |
| 4.2.4 Verify timestamp displays correctly. | PASS | | |
| 4.3 Reply Messages | PASS | | |
| 4.3.1 Verify reply messages show parent message (one-line preview). | PASS | | |
| 4.3.2 Verify connecting visual line appears. | PASS | | |
| 4.3.3 Verify replies are visually distinct but aligned to message sender orientation. | PASS | | |
| 4.4 Bot Messages | PASS | https://github.com/xactai/Communitiful/issues/13 | Bug Raised, Fixed, Retested and Closed |
| 4.4.1 Verify bot messages show bot avatar + bot name (e.g., ZenBot, Dr. Bot). | PASS | https://github.com/xactai/Communitiful/issues/13 | Bug Raised, Fixed, Retested and Closed |
| 4.4.2 Verify bot message bubbles have unique color/styling. | PASS | https://github.com/xactai/Communitiful/issues/13 | Bug Raised, Fixed, Retested and Closed |
| 4.4.3 Verify timestamp displays correctly. | PASS | https://github.com/xactai/Communitiful/issues/13 | Bug Raised, Fixed, Retested and Closed |
| 4.5 Patient Helper Messages | PASS | | |
| 4.5.1 Verify left-aligned message. | PASS | | |
| 4.5.2 Verify uses “Patient Helper” persona tag. | PASS | | |
| 4.5.3 Verify style is distinct but non-human avatar (neutral icon). | PASS | | |

## 5. Timestamp Formatting

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 5.1 Verify timestamps show relative formats: “now”, “7 h ago”, “8 h ago” | PASS | | |
| 5.2 Verify timestamps update dynamically as time passes. | PASS | | |
| 5.3 Verify timezone is consistent with system time. | PASS | | |
| 5.4 Verify timestamp is always visible and not overlapping the bubble. | PASS | | |

## 6. Scrollable Chat Area

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 6.1 Verify chat history is vertically scrollable. | PASS | | |
| 6.2 Verify latest message stays pinned at bottom on initial load. | PASS | | |
| 6.3 Verify when user scrolls up, auto-scroll stops (no snapping back). | PASS | | |
| 6.4 Verify returning to bottom resumes auto-scroll on new messages. | PASS | | |
| 6.5 Verify infinite scroll or pagination loads older messages correctly. | PASS | | |

## 7. Message Composer (Bottom Input)

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 7.1 Verify composer is fixed at bottom of the screen. | PASS | | |
| 7.2 Verify placeholder text: “Share with fellow companions…” | PASS | | |
| 7.3 Verify emoji picker icon is visible on the left. | PASS | | |
| 7.4 Verify send button icon is visible on the right. | PASS | | |
| 7.5 Verify composer expands vertically for long messages. | PASS | | |
| 7.6 Verify send button is enabled only when text is present. | PASS | | |
| 7.7 Verify hitting send clears composer and posts message to chat. | PASS | | |

## 8. Footer Identity Badge

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 8.1 Verify mini-identity badge appears on bottom-left area. | PASS | | |
| 8.2 Verify badge shows: user avatar, nickname, tags (“Anon”, “Moderated”, “On-site”) | PASS | | |
| 8.3 Verify badge remains fixed and does not scroll with chat. | PASS | | |

---

# Chatroom Rate Limiting Mechanism

---
## 1. Rate Limiting – Basic Functionality

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 1.1 Verify user can send the first 5 messages within 60 seconds. | PASS | | |
| 1.2 Verify the 6th message (within same 60s window) is blocked. | PASS | | |
| 1.3 Verify warning text: "You're sending messages too quickly. Please wait X seconds." | PASS | | |
| 1.4 Verify user cannot bypass limit by clicking send repeatedly (spam clicking). | PASS | | |
| 1.5 Verify rate-limit is lifted automatically after 60 seconds without refresh. | PASS | | |

## 2. Rolling Window Behavior

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 2.1 Verify warning message appears non-intrusively near input. | PASS | | |
| 2.2 Verify warning appears automatically upon multiple inputs in a minute. | PASS | | |
| 2.3 Verify warning does not overlap other components across devices. | PASS | | |

## 3. Negative Test Cases

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 3.1 Verify rate-limiting is enforced even if multiple tabs are opened. | PASS | | |

---

# AI Agent Auto-Reply 

---

## 1. Basic Auto-Reply Functionality

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 1.1 Verify AI agent sends automatic reply after 15 minutes of no human response. | PASS | | |
| 1.2 Verify AI agent does not send a reply if user responds before 15 minutes. | PASS | | |
| 1.3 Verify AI auto-reply content is correct and follows expected format. | PASS | | |
| 1.4 Verify AI sends reply only once per 15-minute inactivity period. | PASS | | |

## 2. Timer & Inactivity Handling

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 2.1 Verify 15-minute inactivity timer starts after last human message. | PASS | | |
| 2.2 Verify timer resets if user sends a message before 15 minutes. | PASS | | |
| 2.3 Verify timer behaves correctly if multiple messages are sent in a row. | PASS | | |

## 3. UI / UX Validation

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 3.1 Verify AI message is clearly distinguishable from human messages. | PASS | | |
| 3.2 Verify notification (if any) appears for AI message. | PASS | | |
| 3.3 Verify user can continue typing without interruption when AI reply appears. | PASS | | |

## 4. Edge Cases

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 4.1 Verify AI reply triggers correctly after user leaves chat idle for exactly 15 minutes. | PASS | | |
| 4.2 Verify behavior if multiple users in same room are inactive simultaneously. | PASS | | |
| 4.3 Verify AI does not reply if human resumes conversation just before 15 minutes. | PASS | | |

## 5. Negative Test Cases

| Test Scenario / Case | Result | Linked Bugs | Comments |
|---|---|---|---|
| 5.1 Verify AI reply is not triggered if the last message is from another AI. | PASS | | |


