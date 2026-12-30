# Doctor Appointment Management System (MERN Stack)

A full-stack Doctor Appointment Management System built using the **MERN Stack (MongoDB, Express.js, React.js, and Node.js)**. The application provides separate interfaces for patients, doctors, and administrators to manage doctor profiles, healthcare services, appointments, and online payments.

---

## Key Features

- **Patient Management:** Patient authentication and appointment history.
- **Doctor Management:** Doctor registration, login, profile management, specialization, availability, and schedule management.
- **Appointment Booking:** Book, view, update, cancel, and manage doctor appointments.
- **Healthcare Services:** Browse available healthcare services and book service appointments.
- **Admin Dashboard:** Manage doctors, healthcare services, appointments, and service appointments.
- **Authentication & Authorization:** Integrated Clerk authentication for secure user access and JWT-based doctor authentication.
- **Online Payments:** Integrated Stripe Checkout for secure appointment and service payments.
- **Image Uploads:** Image upload functionality with Cloudinary integration.
- **Appointment Tracking:** Manage appointment statuses such as Pending, Confirmed, Rescheduled, Completed, and Canceled.
- **RESTful APIs:** Developed backend APIs for doctor management, appointments, services, and payment processing.
- **Responsive UI:** Designed user-friendly interfaces for different user roles.

---

## Tech Stack

### Frontend
- React.js
- JavaScript (ES6+)
- HTML5
- CSS3
- Tailwind CSS
- Vite
- React Router DOM
- Axios
- React Hot Toast

### Backend
- Node.js
- Express.js
- RESTful APIs
- JWT Authentication
- Clerk Authentication
- Multer

### Database
- MongoDB
- Mongoose

### Third-Party Integrations
- Stripe Payment Gateway
- Cloudinary (Image Uploads)
- Clerk Authentication

### Development Tools
- Git
- GitHub
- VS Code
- npm

---

## Project Structure

```text
Doctor-Appointment-System/
│
├── Frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── Backend/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── package.json
│   └── server.js
│
├── admin/
│   ├── src/
│   ├── public/
│   └── package.json
│
└── .gitignore
```

---

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/USERNAME/doctor-appointment-system.git
cd doctor-appointment-system
```

### 2. Install Backend Dependencies

```bash
cd Backend
npm install
```

### 3. Configure Backend Environment Variables

Create a `.env` file inside the Backend folder.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string

CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

JWT_SECRET=your_jwt_secret

STRIPE_SECRET_KEY=your_stripe_secret_key

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

FRONTEND_URL=your_frontend_url
```

Add your own credentials. Never upload actual API keys, passwords, or secret environment variables to GitHub.

### 4. Start the Backend Server

```bash
npm start
```

The backend runs on:

```text
http://localhost:5000
```

### 5. Install Frontend Dependencies

Open a new terminal:

```bash
cd Frontend
npm install
```

Create the frontend `.env` file:

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

Configure the frontend API base URL according to your backend server.

### 6. Start the Frontend

```bash
npm run dev
```

### 7. Install Admin Dependencies

Open another terminal:

```bash
cd admin
npm install
```

Create the admin `.env` file:

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
```

### 8. Start the Admin Panel

```bash
npm run dev
```

---

## Third-Party Configuration

The following services require their own accounts and configuration:

- **MongoDB Atlas:** Database hosting and connection.
- **Clerk:** User authentication and access management.
- **Stripe:** Online payment processing.
- **Cloudinary:** Image uploads and image storage.
