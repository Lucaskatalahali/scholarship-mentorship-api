
# 🎓 Scholarship Mentorship Platform API

A RESTful API for a scholarship mentorship platform designed to help students discover scholarship opportunities and receive guidance throughout the application process.

## ✨ Features

- **Authentication & Authorization:** Registration, login, email confirmation, password recovery, and role-based access control.
- **Scholarships:** Browse, filter, and manage scholarship opportunities.
- **Applications:** Submit and manage scholarship applications.
- **User Management:** Different access levels for Applicants, Mentors, and Administrators.
- **Payment Tracking:** Manage payment records and verification.
- **Email Notifications:** Account confirmation and password recovery emails.
- **In-App Notifications:** Manage platform notifications.
- **Document Uploads:** Handle application documents and attachments.
- **Data Validation:** Request validation using FluentValidation.

## 🛠️ Tech Stack

- **Language:** C#
- **Framework:** .NET 10, ASP.NET Core Minimal APIs
- **Database:** PostgreSQL
- **ORM:** Entity Framework Core
- **Authentication:** ASP.NET Core Identity, JWT
- **Validation:** FluentValidation
- **API Documentation:** OpenAPI / Scalar


## 📁 Project Structure

```text
ScholarshipPlatform/
├── Authentication/
│   └── Dtos/
├── Common/
│   └── Exceptions/
├── Courses/
│   └── Dtos/
├── Data/
├── Email/
├── Feedbacks/
│   └── Dtos/
├── Migrations/
├── Notifications/
│   └── Dtos/
├── Payments/
│   └── Dtos/
├── ScholarshipApplications/
│   └── Dtos/
├── Scholarships/
│   └── Dtos/
├── Storage/
├── SuccessStories/
│   └── Dtos/
├── Users/
│   └── Dtos/
├── App_Data/
├── assets/
├── wwwroot/
├── Program.cs
└── ScholarshipPlatform.csproj
```

### Folder Overview

| Folder | Description |
|---|---|
| `Authentication/` | Authentication, JWT and account recovery |
| `Common/` | Shared components and global exception handling |
| `Courses/` | Course management |
| `Data/` | Database context and configuration |
| `Email/` | Email sending services |
| `Feedbacks/` | Feedback management |
| `Migrations/` | Entity Framework Core database migrations |
| `Notifications/` | Notifications and newsletter subscriptions |
| `Payments/` | Payment management |
| `ScholarshipApplications/` | Scholarship application workflows |
| `Scholarships/` | Scholarship management |
| `Storage/` | File storage abstraction and local implementation |
| `SuccessStories/` | Scholarship success stories |
| `Users/` | User management and document handling |
| `App_Data/` | Application data and uploaded user documents |
| `wwwroot/` | Static files and public uploads |
| `assets/` | Project-related assets |


## 👨‍💻 Author

**Lucas Katalahali**

[LinkedIn](https://www.linkedin.com/in/lucas-katalahali/)
