# OWASP Juice Shop – Security Logging Enhancement

## 📌 Project Overview
This project is based on the **OWASP Juice Shop** vulnerable web application.  
The goal was to enhance the application with **security logging** and follow basic **secure coding best practices**.

---

## 🛠 Implemented Tasks
- Added a **Winston-based logger** that records events to:
  - Console
  - `security.log` file
- Implemented **security best practices checklist**:
  - ✅ Validate all inputs
  - ✅ Use HTTPS for secure data transmission
  - ✅ Hash and salt passwords before storage
- Configured `.gitignore` to exclude sensitive files (e.g., logs, environment files)
- Tested logging functionality with simulated events

---

## 📂 Project Structure
