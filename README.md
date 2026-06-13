# 🍔 FoodRush - Food Ordering App

FoodRush is a modern and fully responsive food ordering web application built using React.js, Vite, Context API, Tailwind CSS, and React Toastify. Users can browse food items, search dishes, filter by categories, add items to the cart, manage quantities, rate dishes, and place orders through an intuitive user interface.

---

## 🚀 Live Demo

🔗 Live Website:https://foodrush-delivery.netlify.app/

---

## 👨‍💻 Connect With Me

### GitHub
🔗 https://github.com/yojana2003?tab=repositories

### LinkedIn
🔗 https://www.linkedin.com/in/yojana-chaudhari-086924397/
---

## ✨ Features

- 🔍 Search food items instantly
- 🍕 Filter dishes by category
- 🛒 Add items to cart
- ➕ Increase item quantity
- ➖ Decrease item quantity
- 🗑️ Remove items from cart
- ⭐ Interactive star rating system
- 💰 Automatic subtotal, tax, and total calculation
- 📱 Fully responsive design
- 🔔 Toast notifications for user actions
- 🌱 Veg & 🍗 Non-Veg indicators
- ⚡ Fast performance using Vite

---

## 🛠️ Technologies Used

- React.js
- Vite
- Tailwind CSS
- Context API
- React Icons
- React Toastify

---

## 📂 Project Structure

```bash
src/
│
├── assets/
│   └── Food Images
│
├── Components/
│   ├── Card.jsx
│   ├── Card2.jsx
│   └── Nav.jsx
│
├── Context/
│   └── UserContext.jsx
│
├── pages/
│   └── Home.jsx
│
├── Category.jsx
├── Food.jsx
├── App.jsx
├── main.jsx
└── index.css
```

## 🧠 Key Concepts Used

- React Functional Components
- React Hooks
  - useState
  - useContext
  - useEffect
- Context API State Management
- Conditional Rendering
- Array Methods
  - map()
  - filter()
  - reduce()
- Event Handling
- Responsive UI Design

---

## 📊 Cart Calculation Logic

```javascript
const subTotal = cart.reduce(
  (total, item) => total + item.qty * item.price,
  0
);

const deliveryFee = 20;
const taxes = subTotal * 0.5 / 100;
const total = Math.floor(subTotal + deliveryFee + taxes);
```

---

## 🎯 Future Enhancements

- ❤️ Wishlist Feature
- 👤 User Authentication
- 💳 Payment Gateway Integration
- 📦 Order Tracking
- 🌙 Dark Mode
- 🗄️ Backend Integration
- ⭐ Save User Ratings


### ⭐ If you like this project, don't forget to star the repository!
