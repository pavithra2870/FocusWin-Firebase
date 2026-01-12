# FocusWin + Spaces

Try it out: https://focuswin-frontend.onrender.com/ (Mobile optimization on the way)

FocusWin is a high-performance productivity platform that blends gamified habit tracking with enterprise-grade collaboration features. 

Originally built as a personal task manager, the "Spaces" update transforms the application into a real-time collaborative environment where teams can manage shared goals, assign responsibilities, and visualize collective progress through a unified analytics dashboard.

## Technical Stack

* **Frontend:** React.js (Hooks, Context API, Production-grade state management).
* **Backend & Infrastructure:** Firebase Ecosystem.
* **Database:** Cloud Firestore (Real-time NoSQL).
* **Authentication:** Firebase Auth (Multi-provider: Email/Password, Google OAuth).
* **Serverless Logic:** Firebase Cloud Functions (Node.js).
* **Deployment:** Render / Firebase Hosting.
* **Notifications:** Firebase Cloud Messaging (FCM).

## Core Features

### 1. Collaborative Spaces

The standout feature is the Spaces architecture. A user can initialize a shared workspace and invite collaborators via a secure email-lookup service.

* **Multi-User Management:** Owners can manage member permissions and track contributions.
* **Shared Task Delegation:** Tasks within a Space can be assigned to multiple users simultaneously.
* **Real-Time Sync:** Utilizing Firestore Listeners, every update made by a teammate is reflected across all devices in milliseconds.

### 2. Intelligent Task Management

* **Granular Recurrence:** Support for daily, weekly (specific days), and monthly task cycles.
* **Productivity Analytics:** A custom-built visualization engine that calculates user streaks, completion rates, and identifies most/least productive periods using localized time-zone logic.
* **Contextual Notes:** Shared tasks include a persistent note-taking service for collaborative brainstorming and status updates.

### 3. Automated Notification Service

The platform features a serverless worker that monitors task deadlines.

* **User-Defined Latency:** Users can specify exactly how many hours before a deadline they wish to receive an alert (e.g., 5 hours prior).
* **Automated Triggers:** A scheduled Cloud Function processes these preferences hourly to send mail/push notifications.

### 4. Hybrid Dashboard

The dashboard aggregates data from two distinct streams: the user's private "My Day" tasks and shared "Space" tasks. This provides a holistic view of both personal growth and professional commitments.

## Database Architecture

The system utilizes a relational-style NoSQL structure designed for high scalability:

* **Users Collection:** Stores profiles and notification preferences.
* **Spaces Collection:** Maps user UIDs to shared project environments.
* **Tasks Collection:** Contains all task metadata, linked via `spaceId` for team tasks or `userId` for private entries.

## Security & Reliability

* **Firestore Security Rules:** Access is strictly limited at the database level. Users can only read/write documents where their UID is explicitly present in the `memberIds` or `ownerId` fields.
* **Data Integrity:** The application handles local time-zone offsets (IST/UTC) through a custom date-formatting utility, ensuring deadlines remain consistent at 23:59 regardless of server-side shifts.
