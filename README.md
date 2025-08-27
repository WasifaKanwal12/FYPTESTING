
# Memory Monitor: Testing Documentation

This repository contains the comprehensive testing documentation for **Memory Monitor**, a mobile application designed to support Alzheimer's patients and their caregivers. The app features cognitive games, memory aids, location tracking, geofencing, and AI-powered disease detection.

## 📋 Project Overview

Memory Monitor is a multi-role application (Patient, Caretaker, Doctor) built to enhance the quality of life for Alzheimer's patients. Key functionalities include:

-   **User Authentication & Role-Based Access**
-   **AI-Powered Alzheimer's Detection** from MRI images
-   **Memory Box:** A gallery for familiar faces and memories
-   **Reminder System** for tasks and medications
-   **Real-Time Location Tracking & Geofencing**
-   **Mind Games** for cognitive exercise
-   **Emergency Contact** integration (WhatsApp, calls)

## 🧪 Testing Summary

This document outlines the rigorous testing process undertaken to ensure the application's functionality, reliability, and user experience. The testing strategy covered all aspects of the Software Testing Life Cycle (STLC).

### Types of Testing Performed

1.  **Unit Testing:** Verified individual components (e.g., game logic, API calls, image upload) in isolation.
2.  **Functional Testing:** Validated all features against the defined functional requirements (FRs).
3.  **Business Rule Testing:** Ensured the application adhered to specific business logic and validation rules.
4.  **Integration Testing:** Confirmed that all integrated modules and external services (WhatsApp, FastAPI) work together seamlessly.

## 📁 Key Test Artifacts

The testing process produced detailed test cases for core features, including:

-   **User Registration & Login (FR-1)**
-   **Alzheimer's Disease Detection via MRI (FR-2)**
-   **Memory Box - Image Management (FR-3, FR-7)**
-   **Patient Details Management (FR-4, FR-10)**
-   **Reminders System (FR-5, FR-8)**
-   **Location Tracking & Geofence Alerts (FR-6)**
-   **Emergency Reach Out (FR-9)**
-   **Password Policy & Image Upload Validation**

## 🛠️ Technologies & Tools

-   **Testing Types:** Manual Testing, Unit Testing, Integration Testing, Functional Testing
-   **Platform:** Mobile (React Native)
-   **Backend Integration:** Firebase (Auth, Firestore, Storage), FastAPI (ML Model)
-   **External Services:** Google Maps API, Google Places API, WhatsApp API
-   **Documentation:** Manual test cases, Defect reporting

## 👨‍💻 Skills Demonstrated

-   **Test Planning & Design:** Authored structured test cases with clear objectives, steps, and expected results.
-   **Test Execution:** Meticulously executed test cases across different modules and user roles.
-   **Defect Tracking:** Identified, isolated, and reported bugs with clear steps to reproduce.
-   **Regression Testing:** Ensured new changes did not break existing functionality.
-   **API Testing:** Validated integration with backend services and ML model.
-   **UI/UX Testing:** Verified usability and consistency across the application.
