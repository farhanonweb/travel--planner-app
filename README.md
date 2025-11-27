# 🌍 Travel Planner App

A modern and beautiful Travel Planning web application built using **Next.js 16**,**TypeScript**, **Prisma ORM**, **Neon PostgreSQL**, **Google Maps API**, and  
a smooth drag-and-drop interface to organize trips & itineraries easily.

This project allows users to authenticate using GitHub, create trips, add locations,  
view maps, reorder trip items, and explore places on a 3D interactive globe.

---

## ✨ Features

### 🔐 Authentication (NextAuth v5)
- GitHub OAuth login  
- Prisma Adapter  
- Secure sessions  

### 🗺 Trip Creation & Location Management
- Create trips  
- Add multiple destinations  
- Google Places Autocomplete  
- Store data in Neon PostgreSQL  

### 🧭 Itinerary Drag & Drop
- Reorder itinerary easily using **DND Kit**  
- Smooth transitions & animations  

### 🌐 3D Globe View
- Built with **react-globe.gl**  
- Explore destinations interactively  

### 📸 Media Uploads
- Upload images using **UploadThing**  

---

## 🛠 Tech Stack

| Category        | Technology |
|----------------|-----------|
| **Frontend**   | Next.js 16, React 19, TypeScript |
| **Backend**    | Next.js Route Handlers |
| **Database**   | Prisma ORM, Neon PostgreSQL |
| **Maps**       | Google Maps API |
| **Styling**    | TailwindCSS 4 |
| **Auth**       | NextAuth v5 |
| **Uploads**    | UploadThing |
| **Drag & Drop**| @dnd-kit/core |

---

## 📂 Project Structure

```
TRAVEL-PLANNER/
│
└── travelproject/
    │
    ├── .next/
    │
    ├── app/
    │   ├── api/
    │   │   ├── auth/
    │   │   ├── trips/
    │   │   └── uploadthing/
    │   │
    │   ├── generated/
    │   ├── globe/
    │   ├── trips/
    │   ├── layout.tsx
    │   └── page.tsx
    │
    ├── components/
    │   ├── ui/
    │   ├── auth-button.tsx
    │   ├── map.tsx
    │   ├── Navbar.tsx
    │   ├── new-location.tsx
    │   ├── sortable-itinerary.tsx
    │   └── trip-detail.tsx
    │
    ├── lib/
    │   ├── actions/
    │   │   ├── auth-actions.ts
    │   │   └── trips.ts
    │   │
    │   ├── prisma.ts
    │   ├── upload-thing.ts
    │   └── utils.ts
    │
    ├── node_modules/
    │
    ├── prisma/
    │   ├── migrations/
    │   └── schema.prisma
    │
    ├── public/
    │   └── favicon.ico
    │
    ├── .env
    ├── .env.local
    ├── .gitignore
    ├── auth.ts
    ├── globals.css
    ├── next-env.d.ts
    ├── next.config.ts
    ├── postcss.config.mjs
    ├── package.json
    ├── package-lock.json
    ├── README.md
    └── tsconfig.json
```

---

## 🔧 Installation

### 1️⃣ Install dependencies
```bash
npm install
```

### 2️⃣ Generate Prisma Client
```bash
npx prisma generate
```

### 3️⃣ Run database migrations
```bash
npx prisma migrate dev
```

### 4️⃣ Start the dev server
```bash
npm run dev
```

App will run at:  
👉 http://localhost:3000

---

## 🔐 Environment Variables Setup

### **📌 `.env.local` (Authentication + UploadThing + Google Maps)**

```
AUTH_GITHUB_ID=your_github_client_id_here
AUTH_GITHUB_SECRET=your_github_secret_here
AUTH_SECRET=your_auth_secret_here
UPLOADTHING_TOKEN=your_uploadthing_token_here
GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here
```

---

### **📌 `.env` (Database Only)**

```
DATABASE_URL=your_neon_postgres_connection_url_here
```

---

## 📸 Screenshots

> Add two screenshots inside:  
> `travelproject/public/`

### 🖼 Screenshot 1 – Home Page
```md
![Home Page](./public/screen1.png)
```

### 🖼 Screenshot 2 – Dashboard
```md
![Dashboard](./public/screen2.png)
```

---

## 👨‍💻 Developer

**Built and customized by Farhan Gheri for the Travel Planner project.**

