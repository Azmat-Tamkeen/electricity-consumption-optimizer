# ⚡ Smart Electricity Optimizer

<p align="center">
  A smart web application to monitor electricity consumption, manage electricity bills, and promote energy-efficient usage.
</p>

<p align="center">
  <a href="https://electricity-consumption-optimizer-fzb0.onrender.com">🌐 Live Demo</a> •
  <a href="https://github.com/Azmat-Tamkeen/electricity-consumption-optimizer">💻 Source Code</a>
</p>

---

## 📌 Overview

Smart Electricity Optimizer is a web-based application developed using Python and Flask to help users monitor and manage their household electricity consumption.

The application allows users to track appliance-wise electricity usage, generate electricity bills, analyze consumption patterns through graphical visualizations, and receive useful suggestions to reduce electricity expenses.

It also provides meter image upload and OCR-based reading extraction to make electricity monitoring easier.

## ✨ Key Features

### 👤 User Management
- User registration and login.
- Individual user dashboards.
- Manage personal electricity consumption details.

### ⚡ Appliance Management
- Add and manage electrical appliances.
- Record appliance usage details.
- Calculate electricity consumption based on usage.

### 🧾 Electricity Bill Management
- Generate electricity bills based on consumption.
- View and manage previous bill records.
- Monitor monthly electricity expenses.

### 📸 Meter Reading Extraction
- Upload electricity meter images.
- Extract meter readings using OCR technology.
- Process images using Tesseract OCR and Pillow.

### 📊 Graphical Analysis
- Visualize electricity consumption through graphs.
- Analyze appliance-wise usage.
- Understand electricity consumption patterns.

### 💡 Smart Suggestions
- Get recommendations to reduce electricity usage.
- Identify opportunities to save electricity.
- Monitor electricity budgets.

### 📧 Email Notifications
- Send email alerts for high electricity bills.
- Notify users when their electricity expenses exceed their configured budget.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Database | SQLite |
| Image Processing | Pillow (PIL) |
| OCR | Tesseract, Pytesseract |
| Email Service | SMTP (Gmail) |
| Web Server | Gunicorn |
| Containerization | Docker |
| Deployment | Render |
| Version Control | Git, GitHub |

## 🔄 Application Workflow

1. **User Authentication:** Register or log in to access the application.
2. **Appliance Management:** Add appliances and enter their usage details.
3. **Consumption Calculation:** Calculate electricity usage based on appliance information.
4. **Bill Generation:** Generate electricity bills using recorded consumption.
5. **Meter Image Processing:** Upload meter images and extract readings using OCR.
6. **Graph Analysis:** View graphical representations of electricity consumption.
7. **Smart Recommendations:** Receive suggestions to improve energy efficiency.

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Python 3
- pip
- Git
- Tesseract OCR

### 1. Clone the Repository

```bash
git clone https://github.com/Azmat-Tamkeen/electricity-consumption-optimizer.git
```

### 2. Navigate to the Project Directory

```bash
cd electricity-consumption-optimizer
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Tesseract OCR

Install Tesseract OCR on your system and configure its executable path according to your operating system.

### 5. Run the Application

```bash
python app.py
```

### 6. Open in Browser

Visit:

```text
http://127.0.0.1:5000/
```

## 📁 Project Structure

```text
electricity-consumption-optimizer/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── migrate_db.py
│
├── templates/
│   └── HTML templates
│
├── static/
│   ├── uploads/
│   ├── CSS files
│   ├── JavaScript files
│   └── other static assets
│
└── README.md
```

## 🌐 Live Deployment

The application is deployed on **Render** using Docker.

- **Live Application:** [Open Smart Electricity Optimizer](https://electricity-consumption-optimizer-fzb0.onrender.com)
- **Source Code:** [GitHub Repository](https://github.com/Azmat-Tamkeen/electricity-consumption-optimizer)
- **Deployment Platform:** Render

## 🔐 Configuration & Security Notes

- Gmail credentials are configured using environment variables.
- Never expose passwords, app passwords, or secret credentials in source code.
- The application currently uses SQLite for database storage.
- Render Free uses temporary filesystem storage. Database changes and uploaded files may be lost after restarts or redeployments.
- Persistent storage and stronger account security should be configured before real-world use.

## 🔮 Future Enhancements

- AI-based electricity consumption prediction.
- Monthly and yearly electricity usage reports.
- Advanced energy-saving recommendations.
- Smart meter integration.
- Cloud database and persistent file storage.
- Interactive consumption analytics.

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

If you would like to improve this project, feel free to fork the repository and submit a pull request.

## ⭐ Support

If you find this project useful, consider giving the repository a star!

---

<p align="center">
  Built to make electricity consumption smarter and more efficient. ⚡
</p>
