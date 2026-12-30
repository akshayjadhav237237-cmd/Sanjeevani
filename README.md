<div align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/19/Caduceus.svg/120px-Caduceus.svg.png" alt="Sanjeevani Logo" width="80" />

  # Sanjeevani ⚕️
  
  **Finding help in a medical emergency**
  
  *A shared view of hospital beds, ambulance locations and incoming SOS alerts.*

  [![Live Demo](https://img.shields.io/badge/Live_Demo-Sanjeevani-success?style=for-the-badge)](https://web-bvnagd1qr-akshay-jadhavs-projects-b3a18432.vercel.app)

  [![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
  [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)
  [![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20.0.0-success)](#)
  [![Framework](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](#)
</div>

---

## 📖 What is Sanjeevani?

If someone needs an ICU bed, knowing which hospital is closest is only half the answer. Does it have a bed available, and how soon can an ambulance get there? 

I built **Sanjeevani** around those questions. Patients can look up hospitals and request an ambulance. Hospital staff can update bed counts and see who’s on the way.

---

## ✨ Key Features

- **🚨 SOS**: Share your location with nearby hospitals and emergency contacts.
- **🏥 Hospital search**: Compare ICU beds, specialists and estimated costs nearby.
- **🤖 Sanjeevani assistant**: Ask about symptoms, unfamiliar terms or which specialist to see. It uses Llama 3.1 through Groq.
- **🚑 Ambulances**: Request a ride and follow it on the map.
- **💊 Medication**: Set reminders and check for possible drug interactions.
- **📄 Records**: Keep your medical history, prescriptions and lab reports together and share them with a doctor.

---

## 🎯 Applications & Use Cases

Here’s what each person sees during a request.

### 1. For Patients
- **Emergency Response**: Instantly trigger an SOS to alert nearby hospitals and family members.
- **AI Triage & Symptom Checker**: Describe symptoms to the AI assistant for preliminary guidance before reaching a doctor.
- **Hospital Finder**: Locate the nearest hospitals with available ICU beds or specific specialists, avoiding wasted time during critical moments.
- **Ambulance Booking**: Request and track an ambulance with live ETA updates.

### 2. For Hospitals & Clinics
- **Emergency Preparedness**: Receive advance alerts about incoming emergency patients, including their symptoms and estimated arrival time.
- **Resource Management**: Automatically update bed availability and specialized equipment status to direct patients effectively.
- **Digital Records Access**: Quickly access a patient's critical medical history (allergies, blood type, past surgeries) upon arrival.

### 3. For Ambulance Drivers & Paramedics
- **Optimized Routing**: Receive the fastest route to the patient and the destination hospital, avoiding traffic bottlenecks.
- **Patient Handoff**: Transmit vital signs and preliminary data to the hospital en route.

---

## 🏗️ Architecture & System Design

I keep the web app and API in a **monorepo** managed by Turborepo so they can share code and dependencies.

### System Components
- **Web app**: Next.js 16 (App Router) and React 18 handle rendering. I used Tailwind CSS for styling and Framer Motion for animations.
- **API**: Node.js and Express handle sign-in, SOS routing, live updates and external services.
- **Database**: Mongoose connects to MongoDB for patient records, hospital inventory and ambulance location updates.
- **Assistant**: The app sends symptom questions to Llama 3.1 through Groq.
- **Access**: Supabase handles OAuth 2.0 sign-in and JWT sessions. A user’s role determines which records they can see.

### 🔄 Core Workflows

**1. The SOS Trigger Flow**
The app uses the patient’s GPS coordinates and MongoDB’s `$nearSphere` query to find the three nearest emergency hospitals. It sends the details over WebSockets and requests the closest available ambulance.

**2. AI-Assisted Triage**
You can type or dictate symptoms. A Next.js API route sends the question to Llama 3.1 through Groq. The reply gives preliminary guidance and may suggest using SOS. It can’t diagnose you.

**3. Real-Time Resource Sync**
When hospital staff change a bed count, nearby users get the update through Server-Sent Events (SSE) or WebSockets.

---

## ⚡ Scalability & Performance

I focused on four things that affect how long people wait for a screen to load.
- **Caching**: Next.js and the CDN cache static files and hospital listings.
- **Assistant**: Groq runs the model that answers symptom questions.
- **Hospital search**: MongoDB 2dsphere indexes speed up nearby hospital searches.
- **Mobile use**: The layout targets lower-end phones and slow 3G connections.

---

## 🔒 Data Privacy & Security

Here’s how the app handles patient information.
- **Encryption in transit**: TLS 1.3 protects connections between the client, server and database.
- **Data Anonymization**: AI triage requests are stripped of PII (Personally Identifiable Information) before being sent to external LLM providers.
- **Strict RBAC**: Ambulance drivers only see patient details relevant to transport; hospitals only see full medical histories once a patient is actively routed to them.

---

## 🗺️ Future Roadmap

These are the features I’d like to work on next.
- **[Q3 2026] Wearable Integration**: Direct sync with Apple Health and Google Fit to automatically trigger SOS alerts based on abnormal heart rate or fall detection.
- **[Q4 2026] Live Telemedicine**: Integrated WebRTC video calls allowing paramedics to stream live footage to emergency room doctors while en route.
- **[Q1 2027] National Blood Bank API**: Real-time tracking of specific blood type availability across regional blood banks.
- **[Q2 2027] Multi-Lingual Voice AI**: Expanding the AI assistant to support voice interactions in 15+ regional languages to improve accessibility for non-English speakers.

---

## 💻 Tech Stack

The web app and API share a monorepo.

* **Frontend**: Next.js 16, React, Tailwind CSS, Framer Motion (for fluid animations)
* **Backend**: Node.js, Express.js, TypeScript
* **Database**: MongoDB (Mongoose)
* **AI & Machine Learning**: Llama 3.1 through the Groq API
* **Architecture**: Turborepo / npm workspaces

---

## 🚀 Getting Started

Here’s how to run both parts locally.

### Prerequisites
Make sure you have the following installed:
* [Node.js](https://nodejs.org/en/) (v20 or higher)
* [MongoDB](https://www.mongodb.com/try/download/community) (running locally or via Atlas)
* A free [Groq API Key](https://console.groq.com/) (for the AI Assistant)

### 1. Clone the Repository
```bash
git clone https://github.com/akshayjadhav237237-cmd/Sanjeevani.git
cd Sanjeevani
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Setup Environment Variables
You will need to create `.env` files in both the frontend and backend directories.

**Backend (`apps/server/.env`)**:
```env
PORT=5001
MONGODB_URI=mongodb://localhost:27017/sanjeevni
GROQ_API_KEY=your_groq_api_key_here
CLIENT_URL=http://localhost:3000
```

### 4. Run the Platform
You can start both the frontend and backend servers simultaneously from the root directory:
```bash
npm run dev
```
* The web application will be running at `http://localhost:3000`
* The backend API will be running at `http://localhost:5001`

---

## 📸 Screenshots

*(The dashboard and assistant images below are placeholders.)*

|<img src="https://via.placeholder.com/400x250.png?text=Dashboard+Screenshot" alt="Dashboard" />|<img src="https://via.placeholder.com/400x250.png?text=AI+Assistant+Screenshot" alt="AI Assistant" />|
|:---:|:---:|
| *Patient Dashboard* | *Groq-powered AI Assistant* |

---

## 🤝 Contributing

If you’re planning a change, start with these two files. 
1. Please read our [Contributing Guidelines](CONTRIBUTING.md) to learn how to propose bugfixes and improvements.
2. Review our [Code of Conduct](CODE_OF_CONDUCT.md) to understand our community standards.

## 🛡️ Security

If you discover a security vulnerability within Sanjeevani, please refer to our [Security Policy](SECURITY.md) for instructions on how to responsibly disclose it.

## 📄 License & Code of Conduct

- **License:** Distributed under the **Apache License 2.0**. See [LICENSE](LICENSE) for details.
- **Code of Conduct:** We expect all participants to adhere to our [Code of Conduct](CODE_OF_CONDUCT.md).
 
