# 🛡️ AI-Based Web Security & SQL Injection Detection System

![Project Banner](1.jpg)

## 📌 Overview

The **AI-Based Web Security & SQL Injection Detection System** is an advanced cybersecurity project developed using **Python**, **Django**, **Machine Learning**, and **Regex-based Detection** techniques to identify and prevent multiple web-based attacks in real time.

The system combines **Machine Learning models**, **Rule-Based Detection**, and **Real-Time Monitoring** to secure web applications against common vulnerabilities such as:

- SQL Injection (SQLi)
- Cross-Site Scripting (XSS)
- Command Injection
- Local File Inclusion (LFI)
- Server-Side Template Injection (SSTI)
- Brute Force Attacks

The project provides both:
- ⚠️ A Vulnerable Login Module (for attack testing)
- 🛡️ A Secure Aegis Login Module (for attack prevention)

---

# ✨ Features

✅ Real-Time SQL Injection Detection  
✅ AI-Based Attack Classification  
✅ Machine Learning Security Models  
✅ Regex-Based Threat Detection  
✅ Cross-Site Scripting (XSS) Prevention  
✅ Command Injection Protection  
✅ Path Traversal / LFI Detection  
✅ SSTI Attack Detection  
✅ Brute Force Protection  
✅ IP Blocking System  
✅ Admin Security Dashboard  
✅ Real-Time Security Monitoring  
✅ PDF Security Report Generation  
✅ Django Authentication System  
✅ Secure Password Hashing using bcrypt  

---

# 🛠️ Tech Stack

## Programming Language
- Python

## Framework
- Django

## Machine Learning
- Random Forest
- Logistic Regression
- Gaussian Naive Bayes
- Multinomial Naive Bayes
- TF-IDF Vectorization

## Database
- SQLite3
- MySQL

## Frontend
- HTML
- CSS
- JavaScript

## Libraries & Tools
- OpenCV
- NumPy
- Pandas
- Scikit-learn
- bcrypt
- Regex
- Chart.js
- ReportLab

---

# 🧠 Attack Detection Modules

The system detects and prevents the following attacks:

| Attack Type | Detection Method |
|-------------|-----------------|
| SQL Injection | ML + Regex |
| XSS | Pattern Detection |
| Command Injection | Regex |
| Path Traversal / LFI | Regex |
| SSTI | Template Pattern Detection |
| Brute Force | Login Attempt Monitoring |

---

# 📊 Machine Learning Performance

## Model Accuracy

| Model | Accuracy |
|------|----------|
| Random Forest | High Accuracy |
| Logistic Regression | Optimized Detection |
| Gaussian Naive Bayes | 84.62% |
| Multinomial Naive Bayes | Efficient Classification |

The system uses **TF-IDF feature extraction** and multiple ML algorithms for attack classification and detection.

---

# 📂 Project Structure

```bash
AI-Web-Security-System/
│
├── manage.py
├── db.sqlite3
├── attack_detector_model.pkl
├── ml_model_metrics.json
├── database.txt
│
├── templates/
├── static/
├── media/
│
├── Vulner/
│
├── requirements.txt
├── run3120.bat
└── README.md
```

---

# ⚙️ Installation

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Web-Security-System.git
cd AI-Web-Security-System
```

---

## 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

#### Windows
```bash
venv\Scripts\activate
```

#### Linux / Mac
```bash
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

Or manually install:

```bash
pip install django
pip install scikit-learn
pip install pandas
pip install numpy
pip install bcrypt
pip install reportlab
```

---

# 🗄️ Database Setup

## Run Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

---

## Start the Server

```bash
python manage.py runserver
```

Open in browser:

```bash
http://127.0.0.1:8000/
```

---

# 🔐 Security Modules

## ⚠️ Vulnerable Login

The vulnerable login module intentionally allows SQL Injection attacks for testing purposes.

### Example SQL Injection Payload

```sql
admin' OR 1=1 --
```

---

## 🛡️ Aegis Secure Login

The secure login module detects and blocks malicious payloads using:

- Machine Learning Models
- Regex Pattern Detection
- IP Monitoring
- Brute Force Detection

---

# 📈 Admin Dashboard Features

✅ Security Analytics Dashboard  
✅ Attack Statistics Visualization  
✅ Attack Logs Monitoring  
✅ Brute Force Detection Logs  
✅ IP Blocking Management  
✅ Account Release Requests  
✅ PDF Security Report Generation  
✅ Real-Time Monitoring Interface  

---

# 📸 Screenshots

## Real-Time Security Monitoring

![Security Monitoring](a.png)

---

# 🧪 Testing the System

## SQL Injection Test

```sql
admin' OR 1=1 --
```

Expected Result:
- Vulnerable Login → Access Granted
- Secure Login → Attack Blocked

---

## XSS Attack Test

```html
<script>alert(1)</script>
```

Expected Result:
- XSS attack detected and blocked

---

## Command Injection Test

```bash
; cat /etc/passwd
```

Expected Result:
- Command Injection blocked

---

## Path Traversal Test

```bash
../../../../etc/passwd
```

Expected Result:
- Path Traversal blocked

---

## SSTI Test

```python
{{7*7}}
```

Expected Result:
- SSTI attack blocked

---

# 🔥 Future Enhancements

- AI-Powered Threat Intelligence
- Cloud-Based Attack Monitoring
- Live Intrusion Detection System
- SIEM Integration
- Docker Deployment
- Multi-Factor Authentication (MFA)
- API Security Layer
- Real-Time Threat Alerts

---

# 👨‍💻 Author

## Teja Chinthakindi

📧 Email: tejachinthakindi005@gmail.com  
💼 LinkedIn: https://www.linkedin.com/in/chinthakindi-teja-14a64b300/  
🐙 GitHub: https://github.com/TEJA-1PER

---

# ⭐ Support

If you like this project:

⭐ Star this repository  
🍴 Fork this repository  
📢 Share with others  

---
# 🚀 Project Highlights

- Developed a secure AI-powered cybersecurity system
- Implemented ML-based attack classification
- Built real-time web attack monitoring dashboard
- Integrated brute-force prevention mechanisms
- Designed secure authentication workflows
- Applied Django ORM and bcrypt security practices
- Created real-time analytics and reporting system
