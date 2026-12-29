# 🍔 CustomOrder – Food Ordering Application

CustomOrder is a responsive food ordering web application built using React.js. It allows users to browse food items, customize their meals, manage cart items, place orders, and view order tracking information.

The application uses Zustand for global state management and Vitest for automated testing.

## 🚀 Features

- Responsive and user-friendly interface
- Food menu with category-based filtering
- Customizable food sizes, spice levels, and toppings
- Dynamic price calculation
- Shopping cart with quantity and customization management
- Checkout with customer details validation
- Order confirmation and order history
- Order status tracking and cancellation
- Rule-based food recommendation assistant
- Persistent cart and order data using Local Storage
- Automated testing using Vitest

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React.js 19 | Frontend development |
| Vite | Development and build tool |
| JavaScript (ES6+) | Application logic |
| React Router | Client-side navigation |
| Zustand | Global state management |
| CSS3 | Responsive UI design |
| Local Storage | Data persistence |
| Vitest | Automated testing |
| jsdom | DOM testing environment |

## ⚙️ Application Workflow

Browse Menu → Customize Food → Add to Cart → Checkout → Order Confirmation → Track Order

## 📦 State Management

Zustand is used to manage shared application state through two dedicated stores:

- **Cart Store:** Handles cart items, quantities, customization updates, and item removal.
- **Order Store:** Handles order creation, order history, cancellation, and status management.

Both stores use persistence middleware to retain data across browser refreshes.

## 🤖 Food Recommendation Assistant

The application includes an interactive food assistant that provides recommendations based on user preferences, including:

- Food categories
- Budget
- Spice preferences
- Vegetarian options
- Food names

The assistant uses keyword-based recommendation logic without external AI APIs.

## 🧪 Testing

Vitest is used to verify important application functionality:

- Food price calculations
- Customization validation
- Cart item merging
- Cart customization updates
- Order cancellation
- Order tracking behavior
- Order confirmation navigation

## 📂 Project Structure

```text
src/
├── components/
├── data/
│   └── menu.js
├── features/
│   ├── menu/
│   ├── customization/
│   ├── cart/
│   ├── orders/
│   └── ai/
├── styles/
├── utils/
├── App.jsx
└── main.jsx
```

## 💻 Installation and Setup

Clone the repository:

```bash
git clone <repository-url>
```

Navigate to the project directory:

```bash
cd CustomOrder
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Run automated tests:

```bash
npx vitest run
```

Create a production build:

```bash
npm run build
```

## 📌 Current Limitations

- Frontend-only application
- Data is stored locally in the browser
- No backend or database integration
- No real payment processing
- No live delivery tracking

## 🔮 Future Enhancements

- Node.js and Express.js backend integration
- MongoDB database integration
- User authentication and authorization
- Restaurant administration dashboard
- Online payment integration
- Real-time order status updates
- AI-powered food recommendations

## 👨‍💻 Author

**Pravin R**

Frontend Developer | React Developer

- GitHub: [Pravin13-R](https://github.com/Pravin13-R)
- Portfolio: [View Portfolio](https://pravinportfolio13.netlify.app)

---

Developed as a portfolio project to demonstrate React development, global state management, business logic implementation, and automated testing.
