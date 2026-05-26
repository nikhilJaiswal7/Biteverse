# 🍕 Biteverse: The Future of Food Discovery

Biteverse is a high-performance, video-first food discovery platform that bridges the gap between local food partners and hungry users. Think "TikTok for Food," where you can swipe through delicious reels, save your favorites, and visit your local food heroes.

![Biteverse Logo](https://img.shields.io/badge/Biteverse-v1.0.0-orange?style=for-the-badge)
![React](https://img.shields.io/badge/React-19-blue?style=for-the-badge&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-20-green?style=for-the-badge&logo=nodedotjs)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-success?style=for-the-badge&logo=mongodb)

---

## 📖 Detailed Overview

Biteverse was born out of a simple observation: **Static menus are boring.** People eat with their eyes first. By leveraging short-form vertical video, we allow food partners (restaurants, home chefs, cafes) to showcase their signature dishes in high definition.

### The User Journey
1.  **Discover**: Users land on a zero-friction vertical feed.
2.  **Engage**: Like a dish to boost its popularity or save it to your "Must Try" list.
3.  **Act**: One-tap navigation from a reel to the Food Partner's storefront.

### The Partner Journey
1.  **Content Creation**: Capture a 15-30 second clip of a dish.
2.  **Upload**: Seamlessly upload via our vendor portal.
3.  **Analytics**: Track "Customers Served" and engagement metrics directly on your profile.

---

## ✨ Key Features

### 🎥 Immersive Reel Feed
*   **Vertical Scrolling**: A seamless, full-screen video experience optimized for mobile and desktop.
*   **Smart Autoplay**: High-performance `IntersectionObserver` logic ensures videos play only when in focus, saving bandwidth and battery.
*   **Social Interactions**: Real-time like and save functionality with persistent storage.

### 🏪 Food Partner Ecosystem
*   **Vendor Dashboards**: Dedicated portal for food partners to manage their digital presence.
*   **Profile Management**: Detailed storefronts showing brand metrics like "Total Meals" and "Customers Served."
*   **Direct Discovery**: "Visit Store" integration directly from the video feed.

### 🔐 Secure & Modern Core
*   **Dual Authentication**: Separate login/register flows for Users and Food Partners.
*   **JWT Security**: HttpOnly cookie-based authentication for maximum security against XSS.
*   **Cloud Powered**: Integrated with **ImageKit.io** for optimized global media delivery and automatic video transcoding.

---

## 🛠 Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite, Axios, React Router 7 |
| **Backend** | Node.js, Express 5 (Next Gen), Multer |
| **Database** | MongoDB, Mongoose |
| **Storage** | ImageKit.io (Cloud Video/Image hosting) |
| **Styling** | Modern CSS Variables (Responsive + Dark Mode ready) |

---

## 📂 Project Structure

### Backend
```text
backend/
├── src/
│   ├── controllers/    # Request handlers (Auth, Food, Partner)
│   ├── db/             # Database connection logic
│   ├── middlewares/    # JWT & Auth verification
│   ├── models/         # Mongoose schemas (User, Food, Partner, Likes, Saves)
│   ├── routes/         # Express API endpoints
│   └── services/       # External integrations (ImageKit)
├── server.js           # Entry point
└── .env                # Environment secrets
```

### Frontend
```text
frontend/
├── src/
│   ├── components/     # Reusable UI (ReelFeed, BottomNav)
│   ├── pages/          # Full-page views (Home, Profile, Auth)
│   ├── routes/         # React Router configuration
│   └── styles/         # Modular CSS & Theme variables
├── index.html          # SPA entry
└── vite.config.js      # Build configuration
```

---

## 📡 API Documentation (Core)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register a new regular user | No |
| `POST` | `/api/food-partner/register` | Register a new food partner | No |
| `GET` | `/api/food` | Fetch all food reels | Yes (User) |
| `POST` | `/api/food` | Create a new food item (Video + Data) | Yes (Partner) |
| `POST` | `/api/food/like` | Toggle like status on a dish | Yes (User) |

---

## 🚀 Quick Start

### 1. Prerequisites
*   Node.js (v18+)
*   MongoDB Instance
*   ImageKit.io Account

### 2. Installation
```bash
# Clone the repository
git clone https://github.com/nikhilJaiswal7/Youtube-project-food-view.git

# Install Backend Dependencies
cd backend
npm install

# Install Frontend Dependencies
cd ../frontend
npm install
```

### 3. Environment Setup
Create a `.env` file in the `backend/` directory:
```env
JWT_SECRET=your_secret_here
MONGODB_URI=your_mongodb_uri
IMAGEKIT_PUBLIC_KEY=your_key
IMAGEKIT_PRIVATE_KEY=your_key
IMAGEKIT_URL_ENDPOINT=your_endpoint
```

### 4. Run Development Servers
```bash
# Start Backend (from /backend)
node server.js

# Start Frontend (from /frontend)
npm run dev
```

---

Developed with ❤️ by [Nikhil Jaiswal](https://github.com/nikhilJaiswal7).
