# 📘 Vincense Vitals System – User Guide

This page explains, in **simple and non-technical language**, what is happening and how health vitals move from the **Vincense Watch**, through the **Mobile device**, to the **Vincense Portal**. Everything is documented **on a single page** for easy reading and sharing.

---

## 🏠 Overview – How the System Works

This walkthrough demonstrates:

* How the **Vincense Watch captures vitals** from a user
* How the **Mobile device triggers and collects vitals**
* How data **flows through the system**
* How users finally **see vitals in the Vincense Portal**
<img width="600" height="400" alt="vincense" src="https://github.com/user-attachments/assets/0849181d-2d59-41b7-a6da-1c9e756413fb" />

Think of the system like this:

> **Watch measures → Mobile triggers & syncs → System processes → Portal displays**

---

### Who Is This Guide For

* Business & leadership stakeholders
* Product managers
* QA and demo teams
* Anyone new to the system

No technical background is required to understand this guide.

---

## ⌚📟 Device Flow – Vincense Watch & Mobile Device

### What the Devices Do

* **Vincense Watch** measures health vitals from the user
* **Mobile Device** acts as the control and sync interface

Vitals include:

* Oxygen level (SpO₂)
* Breathing rate (RR)
* Pulse rate
* Skin temperature

---

### What You Learn

1. Vincense Watch is powered on
2. Watch is connected to the Mobile device via Bluetooth through Vincense App.
3. User clicks **“Capture Vitals”** on the Mobile device
4. Watch starts collecting vitals
5. Values appear and change initially
6. Readings become stable after a short time

---

### What This Means (Simple Explanation)

* The watch needs a short **warm-up period**
* Initial changes in values are **expected behavior**
* Stable readings indicate accurate vitals capture

---

### What Users Should Know

* Vitals capture starts only after clicking **Capture Vitals** on Mobile Device.
* First 1–2 minutes are warm-up time
* Once started, vitals are captured automatically

---

### Important Note

The **Vincense Watch** is the **source of truth** for vitals.

All data shown later in the portal originates from the watch, triggered via the Mobile device.

---

## 🖥️ Portal Flow – What Happens in the Vincense Portal

### What the Portal Does

The Vincense Portal **displays vitals data collected from the watch**, in a clear and readable dashboard.

The portal does **not** measure vitals itself.

---

### What You Learn

1. User opens the portal dashboard
2. Patient or device details are visible
3. Vitals values appear on the screen
4. Numbers update automatically
5. Latest readings replace older ones

---

### What This Means (Simple Explanation)

* Portal only shows data it receives from the system
* A small delay compared to the device is normal
* No page refresh is required to see updates

---

### What Users Should Expect

* Automatic updates on the screen
* Slight delay between watch and portal readings
* Always seeing the most recent available value

---

### Current Limitations Observed

* No clear indicator showing when data was last updated
* Users cannot easily tell if data is live or delayed

---

## 🔄 End-to-End Flow (Watch to Portal)

1. Vincense Watch measures vitals
2. Mobile device triggers and syncs data
3. System processes the data
4. Vincense Portal displays the data

> **Watch = Measuring**
> **Mobile = Trigger & Sync**
> **Portal = Showing**

---

## ✅ Key Takeaways for Non-Technical Readers

* Initial fluctuations after capture are expected
* Small delays in the portal are normal
* If the watch is connected and capturing, portal data will follow

---

## 📌 How to Use This Page

* As a **demo narration guide** while playing the videos
* For **onboarding new team members**
* As a **shared reference** during reviews or discussions

---

## 📌 Summary Statement

**VinCense** transforms routine vital monitoring into a **unified digital health intelligence system** — providing **real-time vitals, AI-driven risk insights, screening modules, and trend analytics** in a single dashboard.

**Demo Tip:**
Follow this walkthrough sequence during demos:

> **Patient Overview → Vitals → Screening → Trends → Risk → Notes**

---

## 🔐 Demo Login Details (For Walkthrough & Validation)

### Portal Access

Login URL: [https://portal.vincense.com/login](https://portal.vincense.com/login)

**Dashboard / Admin**

* CODE: `XNE`
* USERNAME: `Xinthe_cadmin`
* PASSWORD: `Admin@123`

**Kit 1 (Device User)**

* CODE: `XNE`
* USERNAME: `kit-01`
* PASSWORD: `User@123`

**Kit 2 (Device User)**

* CODE: `XNE`
* USERNAME: `kit-02`
* PASSWORD: `User@123`

---

## 🧭 VinCense – Smart Health Monitoring Walkthrough

This section explains **what each part of the dashboard represents**, in simple terms, as seen during the demo.

---

## 🟦 Patient Overview Panel

**Objective:** Quickly understand patient identity and background.

### What Is Shown

* **Demographics**: Name, Gender, DOB, Age, Blood Group
* **Lifestyle**: Smoker, Diabetic, Hypertensive
* **Body Metrics**: Height, Weight, BMI, BSA
* **Category**: Xinthe
* **Contact**: Phone number, Reference ID

**Why This Matters:**
The left panel gives instant context before reviewing vitals or risks.

---

## 🟩 Real-Time Vital Cards

**Objective:** Quick visual snapshot of current vitals.

### Vitals Displayed

* Pulse Rate – *71 bpm* (Green)
* SpO₂ – *100%* (Green)
* Skin Temperature – *25°C* (Green)
* Respiratory Rate – *17 bpm* (Green)
* BP / Sugar / BMI – *Auto-filled* (Yellow)
* ISH Score – *78 / 100* (Blue)

**Why This Matters:**
Color coding helps instantly identify whether vitals are normal or need attention.

---

## 🟨 Screening Modules

**Objective:** Standardized preventive health checks.

### Available Screening Options

* Ear
* Eye
* Breath Analyzer
* ECG
* Oral Cancer
* Breast Cancer
* Cervical Cancer
* ANC

**Why This Matters:**
Ensures structured and repeatable screening across patients.

---

## 🟥 Automated Risk Categories

**Objective:** Highlight potential health risks using AI-based scoring.

### Risk Types Shown

* Hypo / Hypertension
* Covid Risk
* Diabetic Risk
* Obesity Risk
* Cardiac Risk
* Respiratory Risk

**How to Read This:**
Indicators progress from **Gray → Red**, showing increasing risk severity.

---

## 📊 Vitals Trend Analysis

**Objective:** Long-term monitoring for early detection of deterioration.

### Vitals Tracked Over Time

* Pulse Rate
* Respiratory Rate
* Skin Temperature
* SpO₂
* Blood Pressure (Systolic / Diastolic)
* Random Sugar
* Fasting Sugar
* Post-Prandial Sugar
* BMI

**Why This Matters:**
Trends reveal patterns that single readings cannot.

---

## 🔄 End-to-End VinCense Workflow

**Objective:** Seamless flow from device to clinician.

### System Flow

1. **Vincense Watch** – Captures RR, SpO₂, Pulse, Skin Temperature
2. **Mobile Device** – Initiates capture and sync
3. **Vincense Cloud** – Stores data, analyzes trends, applies AI scoring
4. **Clinician Portal** – Displays vitals, risks, screening results, and notes

**In Simple Terms:**
Watch measures → System analyzes → Doctor reviews

---

## ⚖ Health Interpretation Ranges

These ranges help interpret vitals quickly.

### Reference Table

* **Respiratory Rate**
  Normal: 12–20 | Medium Risk: 21–24 | High Risk: ≥25 or <12

* **SpO₂**
  Normal: ≥95% | Medium Risk: 90–94% | High Risk: <90%

* **Pulse Rate**
  Normal: 60–100 bpm | Medium Risk: 101–120 bpm | High Risk: >120 or <50

* **Skin Temperature**
  Normal: 33–35°C | High Risk: <33°C or >36°C

---

## ⭐ Key Capabilities

* AI-enabled vitals interpretation
* NCD and chronic disease screening
* Trend-based early deterioration alerts
* Telehealth-ready doctor notes
* PDF and Excel data exports
* Optional radiology integration

---

This single-page guide can be used directly as a **GitHub Wiki Home page**, demo script, or onboarding document.


