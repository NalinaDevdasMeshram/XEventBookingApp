# 🎉 X Event Booking App

A full-stack event booking web application designed to make event discovery, organization, and booking easier through a user-friendly interface.

## 🌐 Live Demo

[Visit X Event Booking App](https://x-event-booking-app.vercel.app/)

## ✨ Features

- Event discovery and browsing.
- Event information and details.
- Event management.
- User-friendly interface.
- Event image management.
- Responsive web application.

*Include only the features implemented in your application.*

## 🛠️ Tech Stack

### Frontend
- React.js
- JavaScript (ES6+)
- HTML5
- CSS3

### Backend
- Node.js
- Express.js
- REST APIs

### Database & Storage
- MongoDB
- Mongoose
- Cloudinary

### Tools & Deployment
- Git
- GitHub
- VS Code
- Postman
- Vercel

## 📂 Project Structure

```text
XEventBookingApp/
│
├── client/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── server.js
│   └── package.json
│
└── README.md
```

*Adjust this structure to match your actual folders.*

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project

```bash
cd XEventBookingApp
```

### 3. Setup Backend

```bash
cd server
npm install
```

Create a `.env` file and configure your environment variables.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Start the backend:

```bash
npm run dev
```

### 4. Setup Frontend

Open another terminal:

```bash
cd client
npm install
npm run dev
```

*Update the commands according to your actual package.json scripts.*

## 📸 Screenshots

Add screenshots of your application here.

```markdown
![X Event Booking Dashboard](./screenshots/dashboard.png)
```

## 📚 Learning Outcomes

- Building full-stack web applications using MERN technologies.
- Creating and integrating REST APIs.
- Managing application data using MongoDB and Mongoose.
- Organizing backend code using controllers, routes, and models.
- Integrating Cloudinary for image storage.
- Deploying web applications using Vercel.

