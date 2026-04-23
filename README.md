# 🏠 Real Estate Platform

A full-stack Real Estate web application where users can list, browse, and manage properties for sale or rent. The system supports role-based access (Admin & Customer), property approval workflow, and search functionality.

---

## 🚀 Live Demo

Backend URL:
https://realestate-backend-vf8j.onrender.com

Frontend URL:
https://realestateappfrontend.netlify.app/

---

## 📂 Project Structure

Real_Estate_App/
│
├── real-estate-backend/
└── real-estate-frontend/

---

## 🛠️ Tech Stack

Backend:
- Java
- Spring Boot
- Spring Security (JWT)
- Spring Data JPA
- PostgreSQL
- Maven

Frontend:
- React
- Axios
- React Router
- Bootstrap

Deployment:
- Backend → Render
- Frontend → Netlify

---

## 👤 Features

Customer:
- Register & Login
- Create / Edit / Delete properties
- Upload property images
- View own listings
- Search properties (location, price, type)
- View property details

Admin:
- View all users
- Update user roles
- Delete users
- Approve property listings
- Delete any property

---

## 🔐 Authentication

- JWT-based authentication
- Role-based access:
  - ROLE_ADMIN
  - ROLE_CUSTOMER

---

## 📦 API Endpoints

Auth:
POST /api/auth/register  
POST /api/auth/login  

Properties:
GET /api/properties  
POST /api/properties  
DELETE /api/properties/{id}  

Admin:
GET /api/admin/users  
DELETE /api/admin/users/{id}  
PUT /api/admin/properties/{id}/approve  
DELETE /api/admin/properties/{id}  

---

## ⚙️ Setup Instructions

1. Clone repository
git clone https://github.com/raviva07/Real_Estate_App.git

2. Backend Setup
cd real-estate-backend

Update application.properties:
spring.datasource.url=jdbc:postgresql://localhost:5432/realestate  
spring.datasource.username=your_username  
spring.datasource.password=your_password  
spring.jpa.hibernate.ddl-auto=update  

Run:
mvn spring-boot:run  

3. Frontend Setup
cd real-estate-frontend  
npm install  
npm run dev  

---

## 🌍 Environment Variables

Frontend (.env):
VITE_API_BASE_URL=https://realestate-backend-vf8j.onrender.com/api  

Backend (Render):
SPRING_DATASOURCE_URL  
SPRING_DATASOURCE_USERNAME  
SPRING_DATASOURCE_PASSWORD  

---

## 🧪 Testing

- JUnit 5
- Mockito

Includes:
- Service tests
- Controller tests
- Repository tests

---

## 📌 Notes

- Admin can delete any property
- Users can delete only their own properties
- Properties must be approved before visible
- JWT used for secure authentication

---

## 👨‍💻 Author

Ravi Varma

---

## ⭐

This project demonstrates full-stack development using Spring Boot and React with real-world features like authentication, role-based access, and deployment.

