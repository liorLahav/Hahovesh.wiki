🏥 Hahovesh Emergency Response App

A mobile application for managing Har Nof Emergency Medical Teams, enabling efficient coordination of volunteer shifts, medical incident reporting, and team communication.

📖 Project Overview

Hahovesh is designed to provide real-time emergency response coordination for volunteer medical teams in Har Nof.
It improves response times and ensures streamlined communication between volunteers, commanders, and administrators.

📚 Wiki Navigation

Use the sidebar or the following quick links to explore documentation:

Architecture
 – System components and diagrams

Design
 – Database structure

Requirements
 – Functional & non-functional requirements

Risk Assessment
 – Identified risks and mitigation plans

Use Case Diagram
 – Visual overview of use cases

Use Case Template
 – Structured use case descriptions

Tests
 – Testing strategy and results

Dry Run
 – Simulation details

Software Documentation & Handover
 – Final documentation package

📱 Key Features

🚨 Event Management: Quick reporting, arrival tracking, auto-navigation, live timers

📢 Messaging System: Role-based communication, urgent alerts, smart distribution

👥 User Management: Registration, approval workflows, permission roles (Volunteer, Dispatcher, Admin)

📊 Reports & Statistics: Event summaries, medical data, response time tracking

🔐 Security: Secure authentication, role-based access

🛠️ Technology Stack

Frontend: React Native (Expo), TypeScript, Tailwind CSS (TWRNC)
Backend: Firebase (Auth, Firestore, Realtime DB, Functions, Cloud Messaging)
State Management: Context API + Custom Hooks

🚀 Getting Started
Prerequisites

Node.js 18+

npm / yarn

Expo CLI

Android Studio (for Android dev)

Firebase project

Installation
git clone <repository-url>
cd Hahovesh
npm install
cp .env.example .env   # Add Firebase credentials here

Running
npx expo run:android

## 📂 Project Structure

```text
Hahovesh/
├── app/                          # Screens (auth, main app, etc.)
├── components/                   # Shared UI components
├── hooks/                        # Context providers & custom hooks
├── services/                     # Firebase and API calls
├── data/                         # Schemas and configs
├── assets/                       # Static files
└── functions/                    # Firebase Cloud Functions
```

👤 Permissions & Workflow

Volunteer: View & report events

Dispatcher: Create events, send messages

Admin: Full system management

New User Flow: Register → Pending → Admin Approval → Access

📞 Support

For questions and issues, contact the development team or open a GitHub issue.

📄 License

Developed for Har Nof Emergency Medical Teams – organizational use only.