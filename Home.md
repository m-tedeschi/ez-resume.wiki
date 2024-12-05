**EZ Resume**

**A. Overview**

**Purpose:**
EZ Resume simplifies the resume creation process, enabling users to generate polished and professional resumes tailored to specific job roles. The app’s goal is to save time, improve the job application experience, and help users impress potential employers.

**Brief Description:**
EZ Resume is a full-stack application that uses pre-designed LaTeX templates to generate professional resumes. Users input their personal and professional details, select a resume template, and download a high-quality PDF. The app is designed to be intuitive, customizable, and efficient.

**Main Features:**
* Customizable templates for various job roles.
* Intuitive forms for entering details like education, skills, and experience.
* Real-time resume preview.
* LaTeX-based PDF generation.
* Seamless download and sharing options.
* Technologies Used:
* Frontend: FlutterFlow, Dart
* Backend: Firebase Firestore, Firebase Cloud Functions
* Third-Party Tools: SendGrid for emails

**B. Architecture**

**Purpose:**
This section details the structure and components of EZ Resume, focusing on how the frontend, backend, and third-party tools interact to provide seamless functionality.

**Frontend Architecture:**
The frontend is built using FlutterFlow, which allows for responsive UI design and seamless navigation. Dart is used as the primary language to create dynamic widgets and handle state management.

**Backend Architecture:**
The backend is powered by Firebase Firestore for structured data storage and Firebase Cloud Functions for serverless operations. These functions handle tasks such as converting user data into LaTeX code, generating PDF resumes, and sending automated emails via SendGrid.

**C. UX Flow**

**Purpose:**
This section describes the user experience flow, including the navigation and interaction within the EZ Resume app.

**Wireframes:**
<img width="646" alt="Screenshot 2024-12-04 at 8 07 55 PM" src="https://github.com/user-attachments/assets/38b8ccb7-2a38-46d4-afb9-1f3b5b4d1c39">

**App Screen Flow:**
* Auth Page: Users sign up or log in.
* Onboarding Page: Users enter additional personal information.
* Homepage: Users manage resumes (create, edit, view/download).
* Add Details Pages: Users add education, experience, skills, and certifications.
* View/Download Page: Users preview and download resumes as PDFs.

**D. Database Schema - INCOMPLETE **

**Purpose:**
This section outlines the structure of the Firestore database, describing collections, documents, and data types.

**Collections and Documents:**
**users Collection:**
**Fields:**
**userId (String)**
**email (String)**
**first_name (String)**
**last_name (String)**
**resume Collection:**
**Fields:**
**resumeId (String)**
**userId (String)**
**Subcollections:**
**certs: Certification details.**
**education: Educational background.**
**experiences: Work experiences.**

Fields and Data Types Example:
{
  "resumeId": "string",
  "template_type": "string",
  "content": {
    "name": "string",
    "skills": "array",
    "experience": "array"
  }
}

**E. Metrics**

**Purpose:**
Track app performance and user engagement using the HEART framework.

**Metrics Collected:**
**Happiness: NPS and user surveys.**
**Engagement: DAU (Daily Active Users) and session lengths.**
**Adoption: New signups and feature usage.**
**Retention: Resume downloads and profile updates.**
**Task Success: Completion rates for resume generation and downloads.**

**F. API Documentation**

**Purpose:**
This section documents the Web APIs and Firebase Cloud Functions used in EZ Resume.

**API Endpoints:**
POST /generateResume: Converts user data into LaTeX and generates a PDF.
POST /sendEmail: Sends the generated resume to the user's email.

**Authentication:**
Firebase Authentication secures all API requests. Tokens are validated for each request.


**G. Backend Services**

**Purpose:**
Detail the configuration and usage of various backend services.

**Authentication:**
Firebase Authentication with email/password ensures secure access.

**Cloud Functions:**
generateResume: Converts data to PDF.
sendEmail: Sends the PDF via email.

**Database Security:**
Firestore security rules restrict access based on userId.

**Metrics/Analytics:**
Firebase Analytics tracks DAU, resume downloads, and NPS surveys.

**Remote Configuration:**
Firebase Remote Config manages A/B testing and toggling features dynamically.