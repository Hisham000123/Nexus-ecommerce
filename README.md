# 🛒 Shop Nexus – MERN Stack E-Commerce Application

Shop Nexus is a full-stack e-commerce web application built using the MERN stack. It provides a platform for users to explore products and manage shopping activities, while administrators can manage products and store operations.

## 🚀 Technologies Used

### Frontend
- React.js
- JavaScript
- Tailwind CSS
- Redux Toolkit

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Express-Formidable

### Tools
- Git & GitHub
- Postman
- Visual Studio Code

## ✨ Features

- User registration and login
- JWT-based authentication
- Role-based authorization
- Product listing and management
- Create, read, update, and delete products
- Product image upload
- Product category management
- Shopping cart
- Order management
- RESTful API architecture
- MongoDB database integration

*Note: Update this list as you implement each feature.*

## 📁 Project Structure

```text
shop-nexus/
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middlewears/
│   ├── config/
│   ├── db.js
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   └── App.jsx
│   └── package.json
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Hisham000123/Nexus-ecommerce.git
```

### 2. Navigate to the Project

```bash
cd Nexus-ecommerce
```

### 3. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Start the backend:

```bash
npm run dev
```

### 4. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | Get all products |
| GET | `/api/products/:id` | Get a product by ID |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/:id` | Update a product |
| DELETE | `/api/products/:id` | Delete a product |

*These are example endpoints. Adjust them to match your actual backend routes.*

## 🔐 Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Backend server port |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret key for JWT authentication |

Never commit your `.env` file or expose your credentials publicly.

## 👨‍💻 Developer

**Muhammed Hisham NK**

- GitHub: [Hisham000123](https://github.com/Hisham000123)
- LinkedIn: [Muhammed Hisham NK](https://www.linkedin.com/in/muhammedhishamnk/)

## 📄 License

This project is developed for learning and portfolio purposes.
