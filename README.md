# 📬 Flask Form Submission App
A simple **Flask web application** that allows users to submit a form with personal details: first name, last name, email, date, and occupation.
When a user submits the form, the app:
- Saves the data to an SQLite database (`data.db`) using SQLAlchemy
- Sends a confirmation email to the user using Flask-Mail

## 🚀 Features
- Web form for user data submission
- Database storage with SQLAlchemy and SQLite
- Email notifications to the user upon submission
- Flash messages for submission confirmation
- HTML templates rendered with Jinja2

## 🧱 Tech Stack
| Component | Description |
|-----------|-------------|
| **Flask** | Python web framework |
| **Flask-Mail** | Sending emails from Python |
| **Flask-SQLAlchemy** | ORM for SQLite database |
| **SQLite** | Lightweight file-based database |
| **Jinja2** | Templating engine for dynamic HTML |
| **Bootstrap / CSS** | Frontend styling (optional) |

## ⚙️ Installation & Setup
### 1️⃣ Clone the repository
```
git clone https://github.com/KyriakosVerveridis/flask-form-app.git
cd flask-form-app
```

### 2️⃣ Create a virtual environment
```
python -m venv venv
# Activate it:
# macOS / Linux
source venv/bin/activate
# Windows
venv\Scripts\activate
```

### 3️⃣ Install dependencies
```
pip install -r requirements.txt
```

### 4️⃣ Configure email credentials
```
Edit your email settings in `main.py`:
app.config["MAIL_SERVER"] = "smtp.gmail.com"
app.config["MAIL_PORT"] = 465
app.config["MAIL_USE_SSL"] = True
app.config["MAIL_USERNAME"] = "your_email@gmail.com"
app.config["MAIL_PASSWORD"] = "your_app_password"
```
⚠️ Security Tip: Never upload real passwords to GitHub. Use a `.env` file or environment variables instead.

### 5️⃣ Run the app
```
python main.py
```
Then open your browser at:
http://127.0.0.1:5001


## 📂 Project Structure
```
flask-form-app/
├── main.py                 # Main Flask application
├── templates/              # HTML templates
│   └── index.html          # Form page
├── static/                 # Optional static files (CSS, JS, images)
├── requirements.txt        # Python dependencies
├── README.md               # Project documentation
└── data.db                 # SQLite database (auto-generated)
```

## 📧 Email Example
Thank you for your submission, Mike.
Here is your data:
First Name: Mike
Last Name: Fasolakis
Date: 2025-10-17
Occupation: Student
Thank you!

