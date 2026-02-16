# ✨ StyleDecor  
### 🏡 Modern Interior Service Booking Platform (Full-Stack MERN Application)

A production-ready service marketplace built with the MERN stack featuring secure authentication, dynamic booking management, and Stripe payment integration.

---

## 🔗 Live Links

🌍 Live Website: https://benevolent-churros-058ead.netlify.app/ 

💻 Client Repository:  https://github.com/RupomPB/style-decor-project-client 

🖥 Server Repository:   https://github.com/RupomPB/style-decor-project-server

---

## 📌 Project Overview

StyleDecor is a full-stack interior design & decoration service booking platform.  
Users can explore services, view service details, book appointments, and complete secure online payments.

This project demonstrates:

- Full MERN stack implementation  
- Authentication & authorization  
- Protected dashboard routes  
- Booking system logic  
- Stripe payment integration  
- Production-ready deployment workflow  

---

## 🏗 Application Architecture

Client (React)  
↓ REST API  
Server (Node + Express)  
↓  
MongoDB Atlas  
↓  
Stripe Payment Gateway  

---

## 🛠 Tech Stack

### Frontend
- React.js
- React Router DOM
- Tailwind CSS
- React Hook Form
- Axios
- React Leaflet (Coverage Map)
- Stripe Checkout
- Context API

### Backend
- Node.js
- Express.js
- MongoDB (Mongoose)
- JWT Authentication
- Stripe API

### Deployment
- Client: Vercel / Netlify
- Server: Render / Railway
- Database: MongoDB Atlas

---

## 🚀 Core Features

### 🔐 Authentication & Authorization
- Email & password login/register
- JWT-based authentication
- Protected routes
- Private dashboard access

### 🛍 Service Module
- Dynamic service listing
- Service details page
- Interactive coverage map
- Responsive UI design

### 📅 Booking System
- “Book Now” modal from service page
- Auto-filled user & service information
- Select booking date & location
- Store booking in MongoDB
- Dashboard → My Bookings section
- Booking status management

### 💳 Stripe Payment Integration
- Secure Stripe Checkout session
- Redirect-based payment flow
- PaymentSuccess confirmation page
- Transaction ID display
- Backend updates booking status to “Paid”
- Paid badge in dashboard
- Disable payment button after success

---

## 🔄 Complete Booking Flow

1. User selects a service  
2. Clicks “Book Now”  
3. Booking modal opens  
4. User selects date & location  
5. Booking stored in database  
6. User clicks Pay  
7. Stripe Checkout session created  
8. On successful payment → PaymentSuccess page  
9. Backend updates booking status  
10. Dashboard shows Paid status  

---

## 📂 Project Structure

### Client

```
src/
 ├── components/
 ├── pages/
 ├── dashboard/
 ├── routes/
 ├── context/
 └── utils/
```

### Server

```
server/
 ├── routes/
 ├── controllers/
 ├── middleware/
 ├── models/
 └── config/
```

---

## 🔐 Environment Variables

### Client (.env)

```
VITE_API_URL=
VITE_STRIPE_PUBLISHABLE_KEY=
```

### Server (.env)

```
PORT=
MONGODB_URI=
JWT_SECRET=
STRIPE_SECRET_KEY=
```

---

## ⚡ Performance & Optimization

- Modular backend architecture
- Secure JWT middleware validation
- Optimized MongoDB queries
- Clean reusable component structure
- Lazy-loaded routes
- Production-ready deployment setup

---

## 🧠 Learning Outcomes

- Full-stack MERN architecture design
- Secure authentication & authorization
- Stripe payment gateway integration
- REST API development
- Dashboard state management
- Protected route implementation
- Real-world booking logic
- Deployment & environment configuration

---

## 📈 Future Improvements

- Admin dashboard
- Role-based access control
- Service review & rating system
- Email notifications
- Real-time booking updates
- Analytics & reporting

---

## 👨‍💻 Developer

Rupom PB  
MERN Stack Developer  

Focused on building scalable, secure, and production-ready web applications.

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub.
