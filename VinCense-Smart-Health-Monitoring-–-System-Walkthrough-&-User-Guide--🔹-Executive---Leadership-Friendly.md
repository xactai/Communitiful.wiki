# 📘 Vincense Vitals System – User Guide

This page explains, in **simple and non-technical language**, what is happening in the demo videos and how health vitals move from the device to the portal. Everything is documented **on a single page** for easy reading and sharing.

---

## 🏠 Overview – How the System Works

### What Do the Videos Show?

The videos together demonstrate:

* How a **Moto device measures vitals** from a user
* How the data **flows through the system**
* How users finally **see vitals in the Vincense Portal**

Think of the system like this:

> **Device measures → System processes → Portal displays**

---

### Who Is This Guide For

* Business & leadership stakeholders
* Product managers
* QA and demo teams
* Anyone new to the system

No technical background is required to understand this guide.

---

## 📟 Device Flow – What Happens on the Moto Device

### What the Device Does

The Moto device is responsible for **measuring health vitals directly from the user**.

Vitals include:

* Oxygen level (SpO₂)
* Breathing rate (RR)
* Skin temperature

---

### What You See in the Video

1. The device is powered on
2. Measurement starts automatically
3. Vitals values appear on the device screen
4. Values change initially
5. Readings become stable after a short time

---

### What This Means (Simple Explanation)

* The device needs a short **warm-up period**
* Early changes in numbers are **normal behavior**
* Once readings stabilize, they can be trusted

---

### What Users Should Know

* No manual action is required after starting
* First 1–2 minutes are warm-up time
* The device continues measuring automatically

---

### Important Note

The Moto device is the **source of truth**.

All data shown later in the portal originates from this device.

---

## 🖥️ Portal Flow – What Happens in the Vincense Portal

### What the Portal Does

The Vincense Portal **displays vitals data collected by the device** in a clear and readable format.

The portal does **not** measure vitals itself.

---

### What You See in the Video

1. User opens the portal dashboard
2. Patient or device details are visible
3. Vitals values appear on the screen
4. Numbers update automatically
5. Latest readings replace older ones

---

### What This Means (Simple Explanation)

* The portal only shows data it receives from the system
* A small delay compared to the device is normal
* No page refresh is required to see updates

---

### What Users Should Expect

* Automatic updates on the screen
* Slight delay between device and portal readings
* Always seeing the most recent available value

---

### Current Limitations Observed

* No clear indicator showing when data was last updated
* Users cannot easily tell if data is live or delayed

---

## 🔄 End-to-End Flow (Device to Portal)

1. Moto device measures vitals
2. Data is sent to the system
3. System processes the data
4. Vincense Portal displays the data

> **Device = Measuring**
> **Portal = Showing**

---

## ✅ Key Takeaways for Non-Technical Readers

* Initial fluctuations on the device are expected
* Small delays in the portal are normal
* If the device is working correctly, portal data will follow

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

1. **VinCense Wearable** – Captures RR, SpO₂, Pulse, Skin Temperature
2. **Mobile App** – Syncs data via Bluetooth
3. **VinCense Cloud** – Stores data, analyzes trends, applies AI scoring
4. **Clinician Portal** – Displays vitals, risks, screening results, and notes

**In Simple Terms:**
Device measures → System analyzes → Doctor reviews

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
