# 📚 Book Store Admin Dashboard

A full-stack **Book Store Management System** built using **Node.js, Express, MongoDB, and EJS**.  
This admin panel allows you to **add, view, edit, and delete** books efficiently through a clean, responsive UI.

---

## 🚀 Features

- 📖 **Manage Books** — Add, view, edit, and delete book entries.  
- 🖼️ **Image Support** — Each book includes a cover image.  
- 💰 **Book Pricing & Description** — Store title, price, and short description.  
- 🔐 **User Authentication** — Login and signup functionality for admin users.  
- 🎨 **Admin Dashboard UI** — Built with Matrix Admin Template for a modern interface.  
- 🗂️ **MVC Architecture** — Clean project structure with Models, Views, and Controllers.  

---

## 🧩 Tech Stack

| Technology | Description |
|-------------|-------------|
| **Node.js** | JavaScript runtime environment |
| **Express.js** | Web framework for Node.js |
| **MongoDB & Mongoose** | Database and ODM for data modeling |
| **EJS (Embedded JavaScript)** | Templating engine for dynamic HTML rendering |
| **Bootstrap / Matrix Admin** | Responsive UI and design components |
| **dotenv** | Environment variable management |

---

## 📁 Folder Structure

```
PR-6-BOOK-STORE/
│
├── configs/
│   └── db.js               # MongoDB connection setup
│
├── models/
│   ├── book.model.js       # Book schema
│   └── user.model.js       # User schema
│
├── public/
│   ├── assets/             # CSS, JS, images
│   └── dist/               # Compiled or static files
│
├── views/
│   ├── pages/              # Main pages
│   │   ├── editbook.ejs
│   │   ├── form-basic.ejs
│   │   ├── login.ejs
│   │   ├── signup.ejs
│   │   └── tables.ejs
│   ├── partials/           # Header and footer includes
│   │   ├── header.ejs
│   │   └── footer.ejs
│   └── index.ejs
│
├── .env                    # Environment variables
├── index.js                # Main server file
├── package.json            # Project dependencies
└── README.md               # Project documentation
```

---

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/devanshi78/PR-6-BOOK-STORE.git
   cd PR-6-BOOK-STORE
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Setup environment variables**
   Create a `.env` file in the root directory:
   ```
   PORT=8081
   MONGO_URI=your_mongodb_connection_string
   ```

4. **Run the server**
   ```bash
   npm start
   ```
   The app will run at [http://localhost:8081](http://localhost:8081)

---

## 👩‍💻 Author

**Devanshi Parekh**  
💼 Full Stack Developer

---

## 📸 Screenshots

### 🏠 Book Management Table
![Book Table Screenshot](public/assets/screenshots/book-table.png)

---

## 📜 License

This project is licensed under the **MIT License** — feel free to use and modify it.
