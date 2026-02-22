# 📸 InstagraamX – Instagram Clone (Django)

InstagraamX is a web-based social media application developed using the Django framework.  
It replicates core Instagram-like functionalities including user authentication, profile management, and image post sharing.

This project demonstrates full-stack web development using Django, SQLite, and modern frontend technologies.

---

## 📌 Project Overview

InstagraamX allows users to:

- Register and create an account
- Login & logout securely
- Upload image posts
- View posts feed
- Manage user profiles
- Handle media uploads

The application follows Django’s MTV (Model-Template-View) architecture.

---

## 🛠 Tech Stack

### Backend
- Python 3
- Django Framework

### Frontend
- HTML5
- CSS3
- JavaScript

### Database
- SQLite (default Django database)

### Environment & Dependency Management
- Pipenv (Pipfile & Pipfile.lock)

---

## 📂 Project Structure

```
instagraamX/
│
├── manage.py
├── db.sqlite3
├── Pipfile
├── Pipfile.lock
│
├── instagraamX/        # Main project configuration
├── users/             # User authentication & profile management
├── posts/             # Post creation and feed management
│
├── templates/         # HTML templates
├── static/            # CSS, JS and static assets
├── media/             # Uploaded images
└── .gitignore
```

---

## ✨ Key Features

### 🔐 User Authentication
- User Registration
- Login & Logout
- Password hashing using Django auth
- Session-based authentication

### 🖼 Post Management
- Upload image posts
- Display posts feed
- Media file handling
- User profile display

### 🎨 UI & Architecture
- Django template inheritance
- Static & media file management
- Clean and structured project organization

---

## 🚀 How to Run the Project

### 1️⃣ Prerequisites
- Python 3.x installed
- Pipenv installed

---

### 2️⃣ Install Dependencies

```bash
pipenv install
pipenv shell
```

---

### 3️⃣ Apply Migrations

```bash
python manage.py migrate
```

---

### 4️⃣ Run the Development Server

```bash
python manage.py runserver
```

Open your browser and go to:

```
http://127.0.0.1:8000/
```

---

## 🔐 Security Features

- Django built-in authentication system
- CSRF protection
- Secure password hashing
- Protected routes using login authentication

---

## 📈 Future Enhancements

- Like & comment functionality
- Follow / Unfollow system
- Real-time notifications
- Direct messaging
- Cloud-based media storage

---

## 👩‍💻 Author

Developed as a Django-based social media web application to demonstrate backend development, authentication systems, and media handling using Python and Django.

If you find this project useful, consider giving it a ⭐ on GitHub.
