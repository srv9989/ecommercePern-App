<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/2ca4fcf7-8811-43fd-bc40-023de172e369" />
<img width="1392" height="908" alt="Screenshot 2026-07-23 at 5 57 29 PM" src="https://github.com/user-attachments/assets/d859e0f0-3b25-4d61-839a-7590c0cd1ef7" />
<img width="1470" height="854" alt="Screenshot 2026-07-23 at 5 58 48 PM" src="https://github.com/user-attachments/assets/6ffb1de8-9610-40b9-b182-1552d05b8aa5" />


# 🛒 PERN Stack E-Commerce Platform

A full-stack production-style E-Commerce application built using the PERN stack (PostgreSQL, Express.js, React, Node.js). 

This project includes authentication, product management, payments, real-time communication, admin features, monitoring, and deployment. The goal was to build a complete scalable application following real-world software engineering practices.

## 🚀 Features

### 🔐 Authentication & User Management
- Secure authentication using Clerk
- User synchronization between Clerk and PostgreSQL using Webhooks
- Role-based access control:
  - Customer
  - Support
  - Admin
- Protected backend routes using Clerk middleware

### 🛍️ E-Commerce Features
- Product listing and management
- Product details page
- Shopping cart functionality
- Order creation and tracking
- Customer order history
- Admin dashboard for product management

### 💳 Payments
- Integrated payment workflow using Polar
- Checkout session handling
- Payment webhook processing
- Automatic order updates after successful payment

### 🗄️ Database
- PostgreSQL database hosted on Neon
- ORM: Drizzle ORM
- Database schema designed with relationships between:
  - Users
  - Products
  - Orders
  - Cart items

### 💬 Real-Time Communication
- Customer support chat using Stream
- Real-time messaging
- Typing indicators
- Message reactions
- Thread conversations
- File uploads
- GIF support
- Video calling integration

### 📷 Media Management
- Image uploads and optimization using ImageKit
- Secure image upload authentication flow
- Optimized product image handling

### 🚨 Monitoring & Error Tracking
- Integrated Sentry for:
  - Error tracking
  - Performance monitoring
  - Debugging production issues
- Structured backend logging for easier troubleshooting

### ⏰ Cron Jobs & Background Tasks
- Implemented scheduled cron jobs for recurring backend tasks.
- Used cron jobs to keep the deployed server active and reduce cold-start delays on free hosting environments.
- Background jobs allow the application to perform automated recurring operations without manual execution.

### 🌐 Deployment
- Full application deployed with a live production URL
- Docker-based deployment setup
- Environment-based configuration management

## 🛠️ Tech Stack

### Frontend
- React
- TypeScript
- Tailwind CSS
- DaisyUI
- TanStack Query
- React Router

### Backend
- Node.js
- Express.js
- TypeScript
- REST APIs

### Database
- PostgreSQL
- Neon
- Drizzle ORM

### Authentication
- Clerk

### Payments
- Polar

### Real-Time
- Stream Chat
- Stream Video

### Storage
- ImageKit

### Monitoring
- Sentry

### Deployment
- Docker
- Render

## 📦 Main Dependencies

### Backend
- express
- typescript
- drizzle-orm
- pg
- zod
- @clerk/express
- @clerk/backend
- @imagekit/nodejs
- @sentry/node
- stream-chat

### Frontend
- react
- tailwindcss
- daisyUI
- tanstack-query

## 🏗️ Project Architecture

```
Frontend (React)
        |
        |
REST API
        |
        |
Backend (Express + TypeScript)
        |
        |
PostgreSQL (Neon)
        |
        |
External Services
 ├── Clerk Authentication
 ├── Polar Payments
 ├── Stream Chat/Video
 ├── ImageKit Storage
 └── Sentry Monitoring
```

## 🔑 Key Engineering Concepts Implemented

- REST API architecture
- Authentication middleware
- Webhook verification and processing
- Role-based authorization
- Database relations
- Secure environment configuration
- Error monitoring
- Background scheduled tasks
- Production deployment workflow

## 📌 What I Learned

While building this project, I worked on:

- Designing a complete full-stack application
- Connecting multiple third-party services
- Handling authentication flows
- Implementing webhooks
- Managing database relationships
- Building scalable backend routes
- Deploying and debugging production applications

## ⭐ Project Status

✅ Authentication completed  
✅ Database integration completed  
✅ Product management completed  
✅ Cart and order flow completed  
✅ Payment workflow completed  
✅ Admin dashboard completed  
✅ Chat and video features completed  
✅ Monitoring setup completed  
✅ Production deployment completed  

This project represents a complete resume-ready full-stack application built with modern technologies.
