******EZ Resume******

# A. Overview

**Project Name:** EZ Resume

**Purpose:**

EZ Resume simplifies the resume creation process, enabling users to generate polished and professional resumes tailored to specific experiences and professional goals. The app’s goal is to save time, improve the job application experience, and help users impress potential employers.

**Brief Description:**

EZ Resume is a full-stack application that uses FlutterFlow and CloudConvert to generate professional PDF resumes based on user-provided details. Users input their personal and professional details, press the generate button, and download a high-quality PDF utilizing a modified version of [Jake's Resume Template](https://github.com/jakegut/resume). The app is designed to be intuitive, easy-to-use, and efficient.

**Main Features:**

* Intuitive forms for entering details like education, skills, and experience
* Resume preview before download
* PDF generation using CloudConvert
* Seamless download to whatever device the user is using (Android, Desktop)

**Technologies Used:**
* Frontend: FlutterFlow, Dart
* Backend: Firebase Firestore, Firebase Cloud Functions, Node.js, CloudConvert API

# B. Architecture

**Purpose:**

This section details the structure and components of EZ Resume, focusing on how the frontend, backend, and third-party tools interact to provide seamless functionality.

**Frontend Architecture:**

The frontend is built using FlutterFlow, which allows for responsive UI design and seamless navigation. Dart is used as the primary language to create dynamic widgets and handle state management. When users click on the "Generate" button, FlutterFlow Custom Actions will grab the user's data from Firestore and pass it to the backend for parsing and resume building.

**Backend Architecture:**

The backend is powered by Firebase Firestore for structured data storage and Firebase Cloud Functions for resume generation and compilation. These functions handle tasks such as processing user data, parsing the data from an encoded JSON string into a usable JSON object. From there, a Node.js script is able to write the LaTeX document containing the resume in Jake's Resume Template. The script then takes the `.tex` document and sends it to CloudConvert for conversion to PDF format and stores it on the Firebase Storage.

# C. UX Flow

**Purpose:**

This section describes the user experience flow, including the navigation and interaction within the EZ Resume app.

**Wireframes:**

<img width="646" alt="Screenshot 2024-12-04 at 8 07 55 PM" src="https://github.com/user-attachments/assets/38b8ccb7-2a38-46d4-afb9-1f3b5b4d1c39">


**App Screen Flow:**

This diagram illustrates the user experience flow of the EZ Resume application. Users start at the **Auth Page**, where they can sign up or log in using their credentials. After authentication, they proceed to the **Onboarding Page**, where they provide additional details like their name and phone number to complete their profile. After that is another onboarding page to gather their location and ZIP code. Once onboarded, users are directed to the **Menu**, which serves as the dashboard with options to enter their details or generate their resume.. From the homepage, users can navigate to various sections to add details, such as **Education**, **Experience**, or **Skills*. each with dedicated forms for structured input. After entering all necessary details, users can preview their resumes on After filling out at least one entry for each of the 3 categories, the homepage will display a **View/Download button** and allow them to generate the resume. After generation completes, they are redirected to a **Preview/Download page**, where a PDF view pane displays the newly-generated resume. The user can then click on the **Download** button to open the PDF and save it to their device. The flow ensures a streamlined and intuitive process, guiding users step-by-step from account creation to generating a professional resume.

# D. Database Schema - INCOMPLETE

**Purpose:**

This section outlines the structure of the Firestore database, describing collections, documents, and data types.

**Collections and Documents:**

users Collection:

User Document Fields:

* created_time (DateTime): the time of user creation
* email (String): email address used at time of creation
* first_name (String): user's first name
* last_name (String): user's last name
* phone_number (String): user's phone number
* state (String): user's state of residence
* town (String): user's town
* uid (String): user's unique ID
* zip_code (String): user's zip code
* experiencesData (List<String>): list of reference names to documents in the resExperiences collection
* educationData (List<String>): list of reference names to documents in the resEducation collection
* skillsData (List<String>): list of reference names to documents in the resSkills collection
* initializedEdu (Boolean): a flag for when the user has inputted at least 1 Education document
* initializedExp (Boolean): a flag for when the user has inputted at least 1 Experience document
* intializedSkills (Boolean): a flag for when the user has inputted at lest 1 Skills document. When all 3 flags are active, the "Generate Resume" button will become available on their Homepage

resExperiences Collection:

Experience Document Fields:

* companyName (String)
* employmentType (String)
* roleTitle (String)
* startDate (String)
* endDate (String)
* bulletPoints (List<String>)

resEducation Collection:

Education Document Fields:
* school (String)
* start (String)
* end (String)
* degree (String)
* location (String)

resSkills Collection:

Skill Document Fields:
* skills (List<String>)

# E. Metrics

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

# F. API Documentation and Core Functionality

**Purpose:**

This section documents the Web APIs and Firebase Cloud Functions used in EZ Resume, including endpoints, request methods, response formats, and authentication mechanisms. These APIs handle critical operations such as resume generation and email notifications.

** Frontend Communication with Backend **

In order to facilitate the passing of database data to the server-side generation script, we first must read the data from the database. This is done using a chain of FlutterFlow Custom Actions. The current chain of actions consists of the following, bound to the "Generate" button on the Homepage:
* customActionFetchSkills: receives a `List<String>` of the Authenticated User's `skillsData` field from their User Doc, referencing the Skill documents they've added. Returns `skillsJSON` as an Action Output Variable containing the JSON-encoded skills data.
* customActionFetchExperiences: receives a `List<String>` of the Authenticated User's `experiencesData` field from their User Doc, which references the Experience documents they've added. Returns `expJSON` as an Action Output Variable containing the JSON-encoded experiences data.
* customActionFetchEducation: receives a `List<String>` of the Authenticated User's `educationData` field from their User Doc, referencing the Education documents they've added. Returns `educationJSON` which is an Action Output Variable containing their JSON-encoded education data.

After these 3 read operations are completed and we have the user's encoded JSON variables, we pass them to a 4th Custom Action:
* createResumeFile: receives a `String` fName, which is the Authenticated User's User Id, along with the 3 Action Output Variables defined above: `skillsJSON`, `expJSON`, and `educationJSON`. This action also encodes the Authenticated User's User Doc into a JSON string. After completing this step, we are ready to talk to the backend and pass the encoded data. The Firebase Cloud Function API call is then defined in the next section. After this API call is completed, we navigate to the **Preview / Download page**.

**API Endpoints:**

POST /buildResumeTex: Processes user data into the correct LaTeX format for Jake's Template. Then sends the generated `.tex` file to CloudConvert for conversion.

**Request and Response Formats**

POST /buildResumeTex
Request Example (where all of the values are JSON-encoded strings derived from the Action Output Variables defined above!)

```
body: {
    'content': userDataJSON,
    'skillsDataJSON': skillsDataJSON,
    'expDataJSON': expDataJSON,
    'eduDataJSON': eduDataJSON
  }
}
```

Successful Response Example:

```
{
    'statusCode': 200,
    'body': "LaTeX file and PDF successfully created for ${fName}"
}
```

Error Response Example:

```
{
  "statusCode": 500,
  "message": "Unauthorized access"
}
```

**Authentication:**

Firebase Authentication secures all API requests. Tokens are validated for each request.


# G. Backend Services

**Purpose:**

Detail the configuration and usage of various backend services.

**Authentication:**
Firebase Authentication with email/password ensures secure access.

**Cloud Functions:**
buildResumeTex: receives the user's JSON-encoded strings from the API call. Parses the strings into usable JSON objects, and then recursively sanitizes each JSON object's string values for safe LaTeX usage. Calls `initializeResume()`, `writeResumeHeader()`, `writeResumeSkills()`, `writeResumeExperiences()`, and `endResume()` with appropriate JSON objects and the user's unique ID in order to generate LaTeX-formatted multi-line strings. Then, the formatted strings are concatenated together, and written to a `[user_id].tex` file in the `ready-to-convert` folder on our Firebase Storage. After that, the `.tex` file is placed in a request to CloudConvert for conversion to `.pdf`. The job is waited to be completed, and the resulting PDF is saved to the `ready-to-convert` bucket as `[user_id].pdf`. The Cloud Function then returns a status 200 for success, or status 500 for error along with the error message.

**Database Security:**
Firestore security rules restrict access based on userId.

**Metrics/Analytics:**
Firebase Analytics tracks DAU, resume downloads, and NPS surveys.

**Remote Configuration:**
Firebase Remote Config manages A/B testing and toggling features dynamically.