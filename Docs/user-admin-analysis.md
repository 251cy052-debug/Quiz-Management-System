# User and Admin Analysis

## 1. User Role

Users can:

- Register a new account.
- Log in to the system.
- View available quizzes.
- Select a quiz category.
- Start a quiz.
- Answer quiz questions.
- Submit the quiz.
- View their score.
- View previous quiz results.
- Track their quiz performance.

## 2. Admin Role

Administrators can:

- Log in to the admin panel.
- Create quiz categories.
- Add new quizzes.
- Add quiz questions.
- Edit quiz questions.
- Delete quiz questions.
- View quiz results.
- Monitor user performance.
- Manage quiz data.

## 3. User Permissions

Users have access to:

- Registration
- Login
- Quiz participation
- Result viewing
- Performance tracking

Users cannot modify quiz questions or categories.

## 4. Admin Permissions

Admins have access to:

- Category management
- Quiz management
- Question management
- Result management
- User performance monitoring

## 5. Authentication

The system requires authentication before accessing protected features.

### User Authentication

Register → Login → Dashboard → Select Quiz → Submit → View Result

### Admin Authentication

Admin Login → Admin Dashboard → Manage Quizzes → Manage Questions → View Results

## 6. Role-Based Access

The system should provide different access levels for Users and Administrators.

User → Quiz Participation

Admin → Quiz and Question Management

## 7. Security Requirements

- User passwords should be stored securely.
- Protected pages should require authentication.
- Admin features should only be accessible to administrators.
- User data should be protected.