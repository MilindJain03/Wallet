# Wallet - Expense Tracker

## Overview

**Wallet** is a full-stack mobile expense tracking application designed to help users manage income and expenses efficiently.  
It includes backend integration, secure authentication, and cloud-based data storage. The application works seamlessly on both **iOS** and **Android** devices.

---

## Features

- User authentication and email verification using **Clerk**
- Signup and login with a 6-digit email verification code  
- Home screen displaying current balance and recent transactions  
- Ability to add new income or expense entries  
- Pull-to-refresh functionality for updated data  
- Option to delete transactions with automatic balance updates  
- Logout functionality to securely end sessions  

---

## Learning Outcomes

By building this project, you will learn how to:

- Develop and deploy an **Express.js** API with **PostgreSQL** using **Neon**
- Implement secure authentication with **Clerk**
- Build a complete mobile app using **React Native** and **Expo**
- Manage state and navigation with **React Navigation**
- Apply **Rate Limiting** using **Redis**
- Deploy both backend and mobile components to the cloud  
- Gain hands-on experience with a beginner-friendly full-stack mobile project  

---

## Environment Configuration

### Backend (`/backend`)

```bash
PORT=5001
NODE_ENV=development

CLERK_PUBLISHABLE_KEY=<your_clerk_publishable_key>
CLERK_SECRET_KEY=<your_clerk_secret_key>

DATABASE_URL=<your_neon_postgres_connection_url>
REDIS_URL=<your_redis_connection_url>

```

### Backend (`/backend`)

```bash
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=<your_clerk_key>
```

##  Run the backend

```bash
cd backend
npm install
npm run dev

```

##  Run the mobile

```bash
cd mobile
npm install
npx expo start
```
