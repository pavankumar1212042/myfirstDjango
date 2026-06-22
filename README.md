# My First Django Project

A beginner-friendly web application built using the Django framework. This project demonstrates the fundamentals of Django, including project setup, database migrations, and running a local development server.

## 🚀 Features

* Built with Django Framework
* Uses SQLite database (default Django database)
* Django Admin Panel support
* Modular project structure
* Ready for adding applications and custom features

## 🛠️ Tech Stack

* Python 3.x
* Django 6.0.6
* SQLite3
* HTML, CSS, JavaScript

## 📂 Project Structure

```
mydjangoproject/
│
├── manage.py
├── myfirstproject/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── db.sqlite3
```

## ⚙️ Installation and Setup

### Clone the Repository

```bash
git clone <repository-url>
cd mydjangoproject
```

### Create a Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install django
```

## 🗄️ Apply Database Migrations

```bash
python manage.py migrate
```

## ▶️ Run the Development Server

```bash
python manage.py runserver
```

Open your browser and visit:

```
http://127.0.0.1:8000/
```

## 🔐 Access Django Admin Panel

Create an administrator account:

```bash
python manage.py createsuperuser
```

Run the server and open:

```
http://127.0.0.1:8000/admin/
```

## 📚 Learning Outcomes

* Understanding Django project structure
* Working with migrations and databases
* Running and managing Django development servers
* Configuring applications and URLs
* Using Django's built-in administration interface

## 🔮 Future Enhancements

* User authentication and authorization
* Custom applications and models
* CRUD functionality
* REST API integration
* Deployment on cloud platforms such as AWS and Heroku

## 👨‍💻 Author

**Pavan A**

* LinkedIn: https://www.linkedin.com/in/pavan-a-968758260
* GitHub: https://github.com/pavankumar1212042/
* Portfolio: https://dreamy-blini-586f5c.netlify.app

---

⭐ If you found this project useful, consider giving it a star on GitHub.
