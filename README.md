# 📘 MentorConnect

MentorConnect is a cross-platform app that helps **students and faculty collaborate** more easily.  
Students can explore projects, apply with a statement of interest, and schedule meetings with faculty – all in one place.  

No more missed emails or confusion — just seamless mentorship.  

**🎯 Goal:** Make mentorship **simple, efficient, and accessible**.  

---

## ✨ Features  

✅ **Secure Login (JWT Authentication)** – Role-based access for students & faculty  
✅ **Project Management** – Faculty post projects, students apply  
✅ **Slot Handling** – Projects auto-close when full  
✅ **Application Review** – Accept, reject, or give feedback  
✅ **Meeting Scheduler** – Request, accept, or reschedule meetings  
✅ **Notifications** – Alerts for applications, updates, and meetings  
✅ **Profiles** – Edit and view student/faculty details  

---

## 👨‍🎓 Student Module  

- 🔎 View and apply for projects  
- 📤 Upload proposals/reports (stored in AWS S3)  
- 📅 Schedule meetings with faculty  
- 🔔 Receive notifications for updates  
- 📝 Manage profile information  

---

## 👩‍🏫 Faculty Module  

- ➕ Post new projects with slots  
- 📑 Review student applications & feedback  
- 🗂 Upload/view feedback on student documents  
- 📅 Accept/reject/reschedule meeting requests  
- 🔔 Get notified about applications and meetings  
- 📝 Update profile details  

---

## 🚀 Setup Instructions  

### 1️⃣ Clone the Repository  
```bash
git clone https://github.com/devikacv20/mentorconnect.git
cd mentorconnect

2️⃣ Frontend Setup (Flutter)
'''bash
cd mentorconnect
flutter pub get
flutter run

3️⃣ Backend Setup (Flask + SQLite)
'''bash
cd mentor_connect_backend
pip install -r requirements.txt
python3 run.py


📌 About the Project

MentorConnect was built to solve a problem we faced as students:
👉 There was no structured, transparent way to connect with mentors.

With this app, mentorship becomes organized, clear, and effective.