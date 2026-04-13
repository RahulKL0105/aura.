# Cloud-Store (Culture Circle)

A modern, full-stack e-commerce platform built with Next.js, featuring a clean design, product discovery, and seamless payment integration.

## 🚀 Technologies Used

### Frontend
- **Framework**: [Next.js 16 (App Router)](https://nextjs.org/)
- **Library**: [React 19](https://reactjs.org/)
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/)
- **Icons**: [Lucide React](https://lucide.dev/)

### Backend & Database
- **Database**: [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (Cloud)
- **ODM**: [Mongoose 9](https://mongoosejs.com/)
- **API**: Next.js Server Components and API Routes

### Third-Party Services
- **Payments**: [Stripe](https://stripe.com/)
- **Image Hosting**: [Cloudinary](https://cloudinary.com/)
- **Deployment**: [Vercel](https://vercel.com/)

---

## ✨ Features
- **Dynamic Product Catalog**: Real-time product listing fetched from MongoDB.
- **Modern UI/UX**: Clean, responsive dashboard with hover effects and high-quality imagery.
- **Search & Filter**: Find products quickly by category.
- **Secure Payments**: Integrated Stripe checkout flow.
- **Database Seeding**: Easily populate the store with professional mock data.

---

## 🛠️ Setup & Installation

### 1. Prerequisites
- Node.js (v20+ recommended)
- MongoDB Atlas account (for the connection URI)

### 2. Installation
Clone the repository and install dependencies:
```bash
cd cloud-store
npm install
```

### 3. Environment Variables
Create a `.env.local` file in the `cloud-store` directory and add your MongoDB connection string:
```env
MONGODB_URI=your_mongodb_connection_string
```

### 4. Database Seeding
To populate the database with the initial catalog, run:
```bash
node seed.js
```

---

## 💻 Running Locally

Start the development server:
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

---

## 🏗️ Project Structure
- `src/app/`: Next.js pages and layouts (App Router).
- `src/lib/`: Database connection and helper functions.
- `src/models/`: Mongoose schemas (Product, Category).
- `public/`: Static assets.
- `seed.js`: Database initialization script.

---

## 📄 License
This project is private and intended for internal use.
