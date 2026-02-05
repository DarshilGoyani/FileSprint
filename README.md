<div align="center">
  <br />
    <a href="https://github.com/yourusername/filesprint" target="_blank">
      <img src="https://img.shields.io/badge/SYSTEM-ONLINE-ccff00?style=for-the-badge&logoColor=black" alt="System Online">
    </a>
  <br />
  <br />

  <h1 align="center">FileSprint_</h1>

  <p align="center">
    <strong>Move Files Without Trace.</strong><br />
    Secure, Ephemeral, Industrial-Grade File Sharing Platform.
  </p>

  <p align="center">
    <a href="https://react.dev/">
      <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
    </a>
    <a href="https://tailwindcss.com/">
      <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
    </a>
    <a href="https://www.typescriptlang.org/">
      <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    </a>
    <a href="https://nodejs.org/">
      <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
    </a>
  </p>
  
  <p align="center">
    <a href="#key-features">Key Features</a> •
    <a href="#tech-stack">Tech Stack</a> •
    <a href="#getting-started">Getting Started</a> •
    <a href="#api-reference">API Reference</a>
  </p>
</div>

<br />

## ⚡ Introduction

**FileSprint** is a modern, privacy-focused file transfer application designed for speed and anonymity. It allows users to upload files and share them via a unique link or UUID. 

Unlike traditional cloud storage, FileSprint is **ephemeral**: files are automatically purged from the server after 24 hours, ensuring zero digital footprint. The UI is crafted with a high-contrast **Industrial/Cyberpunk aesthetic**, focusing on usability and technical precision.

> **Live Demo:** https://filesprint.vercel.app/

---

## 📸 Interface

<div align="center"> 
  <img src="./images/Upload.png" alt="Upload Interface" width="100%" style="border-radius: 10px; border: 1px solid #333;">
</div>

<br/>

<div align="center"> 
  <img src="./images/Recieve.png" alt="Upload Interface" width="100%" style="border-radius: 10px; border: 1px solid #333;">
</div>

<br/>

<div align="center">
  <div>
    <img src="./images/mobile.png" alt="Mobile Interface" width="48%" style="border-radius: 10px; border: 1px solid #333;">
  </div>
</div>

---

## 🚀 Key Features

* **🔒 No Login Required:** Anonymous file sharing without user registration.
* **⏲️ Auto-Expiration:** Automated cron jobs delete files after 24 hours.
* **🎨 Industrial UI:** A high-contrast, professional interface using Tailwind CSS.
* **📱 Responsive Design:** Fully optimized for desktop, tablet, and mobile.
* **⚡ Real-time Progress:** Visual feedback with animated progress bars using Axios.
* **🔗 UUID System:** Secure, unique 128-bit identifiers for every file.
* **🛡️ Size Limits:** Server-side validation for file size limits (200MB).

---

## 🛠️ Tech Stack

### Client Side (Frontend)
* **Framework:** React (Vite)
* **Language:** TypeScript
* **Styling:** Tailwind CSS (Custom "Neon/Void" Theme)
* **Icons:** Lucide React
* **State/Effects:** React Hooks
* **HTTP Client:** Axios
* **Notifications:** Custom Toast Provider

### Server Side (Backend)
* **Runtime:** Node.js
* **Framework:** Express.js
* **Database:** MongoDB (GridFS for file chunks)
* **Scheduling:** Node-Cron (For cleanup tasks)
* **Security:** CORS, Helmet, Rate Limiting

---
