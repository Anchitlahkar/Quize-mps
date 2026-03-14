# Quize

Quize is a React + Firebase quiz platform for schools. Teachers can create and schedule quizzes, and students can attempt tests, view scores, and review results from a single frontend app.

## Stack

- React 18
- Vite
- React Router v6
- Tailwind CSS + DaisyUI
- Firebase Firestore
- Firebase Storage
- SweetAlert2

## Features

- Teacher and student login flows
- Quiz creation with date, time, class, section, subject, and test type
- Support for text and image-based questions
- Student quiz attempts with score and percentage calculation
- Teacher result views and student-wise performance pages

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Create a `.env` file in the project root using the values from `.env.example`.

```env
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_FIREBASE_MEASUREMENT_ID=
```

### 3. Seed Firestore with minimum required documents

The app does not create users automatically. At least one teacher and one student document are required before login will work.

Collection: `Teachers`  
Document ID: `teacher1`

```json
{
  "id": "teacher1",
  "password": "1234",
  "name": "Amit Sharma",
  "class": "IX",
  "quiz": "",
  "subject": "Mathematics"
}
```

Collection: `Student`  
Document ID: `student1`

```json
{
  "id": "student1",
  "password": "1234",
  "name": "Rahul Verma",
  "class": "IX-A",
  "quiz": []
}
```

## Firebase Notes

- Firestore collection `questions` is created automatically when a teacher creates a quiz.
- Student result fields are created automatically when a student submits a quiz.
- Firebase Storage path `files/<filename>` is created automatically when question images are uploaded.
- A Firestore composite index may be needed for `Student(class, name)` because the dashboard queries by `where("class")` and `orderBy("name")`.

## Available Scripts

```bash
npm run start
npm run build
npm run serve
```

## Project Structure

```text
src/
  components/
  firebase/
  pages/
  services/
  styles/
public/
```

## Current Architecture

- Frontend-only application with Firebase as the backend service
- Firestore stores teachers, students, quizzes, and result payloads
- Storage is used for uploaded quiz images
- Route access is controlled in the frontend using localStorage

## Important Limitation

The current login system reads plaintext passwords from Firestore and performs access checks in the frontend. This is suitable for local development only and should be replaced with proper authentication and security rules for production use.
