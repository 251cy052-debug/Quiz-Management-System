# Database Analysis

## 1. Purpose

The database stores users, quiz categories, questions, quiz results, and performance data.

## 2. Quiz Collection

Each quiz contains:

- Topic
- Title
- Description
- Duration
- Total Questions

Example categories:

- Java
- Python
- HTML & CSS
- DBMS

## 3. User Collection

The user collection stores:

- User ID
- Name
- Email
- Password
- Role

Roles:

- User
- Admin

## 4. Question Collection

Each question contains:

- Question ID
- Quiz ID
- Question Text
- Options
- Correct Answer

## 5. Result Collection

Each quiz result contains:

- Result ID
- User ID
- Quiz ID
- Score
- Total Questions
- Correct Answers
- Incorrect Answers
- Date

## 6. Relationships

User → Attempts → Quiz

Quiz → Contains → Questions

User → Generates → Results

Admin → Manages → Quizzes and Questions

## 7. Database Requirements

The database should:

- Store data securely.
- Avoid duplicate records.
- Maintain relationships between data.
- Support fast retrieval of quiz results.
- Allow administrators to update quiz data.
- Store user performance history.