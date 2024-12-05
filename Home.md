******EZ Resume******

****A. Overview****

**Purpose:**

EZ Resume simplifies the resume creation process, enabling users to generate polished and professional resumes tailored to specific job roles. The app’s goal is to save time, improve the job application experience, and help users impress potential employers.

**Brief Description:**

EZ Resume is a full-stack application that uses CloudConvert to generate professional PDF resumes based on user-provided details. Users input their personal and professional details, select a resume template, and download a high-quality PDF. The app is designed to be intuitive, customizable, and efficient.

**Main Features:**

* Customizable templates for various job roles.
* Intuitive forms for entering details like education, skills, and experience.
* Real-time resume preview.
* PDF generation using CloudConvert.
* Seamless download and sharing options.
* Technologies Used:
* Frontend: FlutterFlow, Dart
* Backend: Firebase Firestore, Firebase Cloud Functions
* Third-Party Tools: SendGrid for emails

****B. Architecture****

**Purpose:**

This section details the structure and components of EZ Resume, focusing on how the frontend, backend, and third-party tools interact to provide seamless functionality.

**Frontend Architecture:**

The frontend is built using FlutterFlow, which allows for responsive UI design and seamless navigation. Dart is used as the primary language to create dynamic widgets and handle state management.

**Backend Architecture:**

The backend is powered by Firebase Firestore for structured data storage and Firebase Cloud Functions for serverless operations. These functions handle tasks such as processing user data, converting it into professional PDF resumes using CloudConvert, and sending automated emails via SendGrid.

****C. UX Flow****

**Purpose:**

This section describes the user experience flow, including the navigation and interaction within the EZ Resume app.

**Wireframes:**

<img width="646" alt="Screenshot 2024-12-04 at 8 07 55 PM" src="https://github.com/user-attachments/assets/38b8ccb7-2a38-46d4-afb9-1f3b5b4d1c39">


**App Screen Flow:**

This diagram illustrates the user experience flow of the EZ Resume application. Users start at the **Auth Page**, where they can sign up or log in using their credentials. After authentication, they proceed to the **Onboarding Page**, where they provide additional details like their name and phone number to complete their profile. Once onboarded, users are directed to the **Homepage**, which serves as the dashboard with options to add experiences, create resumes, or view/download existing resumes. From the homepage, users can navigate to various sections to add details, such as **Education**, **Experience**, **Skills**, or **Certifications**, each with dedicated forms for structured input. After entering all necessary details, users can preview their resumes on the **View/Download Page** and download them as polished PDFs. The flow ensures a streamlined and intuitive process, guiding users step-by-step from account creation to generating a professional resume.

****D. Database Schema - INCOMPLETE****

**Purpose:**

This section outlines the structure of the Firestore database, describing collections, documents, and data types.

**Collections and Documents:**

users Collection:

Fields:

* userId (String)
* email (String)
* first_name (String)
* last_name (String)

resume Collection:

Fields:

* resumeId (String)
* userId (String)

* certs: Certification details.
* education: Educational background.
* experiences: Work experiences.

****E. Metrics****

**Purpose:**

Track app performance, user engagement, and overall satisfaction using the HEART framework to ensure the app meets user needs and achieves its goals effectively.

**Metrics Collected:**

**Happiness:**
* Measured using Net Promoter Score (NPS) and user surveys to assess satisfaction with the app's usability and results.

**Engagement:**
* Tracked through Daily Active Users (DAU) and session lengths to understand how frequently users interact with the app.

**Adoption:**
* Monitored by tracking new user signups and the usage of core features like resume creation and editing.

**Retention:**
* Analyzed through metrics like resume downloads, returning users, and profile updates to gauge how often users return to the app.

**Task Success:**
* Measured by the completion rates for key tasks such as generating and downloading resumes, ensuring users can achieve their intended goals without issues.

****F. API Documentation****

**Purpose:**

This section documents the Web APIs and Firebase Cloud Functions used in EZ Resume, including endpoints, request methods, response formats, and authentication mechanisms. These APIs handle critical operations such as resume generation and email notifications.

**API Endpoints:**

POST /generateResume: Processes user data and sends it to CloudConvert to generate a PDF resume.
POST /sendEmail: Sends the generated resume to the user's email.

**Request and Response Formats**

POST /generateResume
Request Example

```
{
  "user_id": "12345",
  "template_type": "modern",
  "content": {
    "name": "John Doe",
    "experience": [
      "Software Engineer at XYZ"
    ],
    "skills": [
      "Programming",
      "Team Leadership"
    ],
    "education": [
      "B.Sc. in Computer Science"
    ]
  }
}
```

Response Example

```
{
  "status": "success",
  "pdf_url": "https://storage.googleapis.com/bucket/resume_12345.pdf"
}
```

POST /sendEmail
Request Example

```
{
  "email": "johndoe@example.com",
  "pdf_url": "https://storage.googleapis.com/bucket/resume_12345.pdf"
}
```

Response Example

```
{
  "status": "email_sent",
  "message": "Resume successfully sent to johndoe@example.com"
}
```

Error Response Example:

```
{
  "status": "error",
  "message": "Unauthorized access"
}
```

**Authentication:**

Firebase Authentication secures all API requests. Tokens are validated for each request.


****G. Backend Services****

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