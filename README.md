# SpendWise – Personal Expense Tracker

SpendWise is a web-based expense tracking application that helps users manage their income, monitor daily expenditures, and keep track of their financial activity. It provides an interactive dashboard to view available balance and visualize spending patterns.

## 🚀 Live Demo

[Visit SpendWise](https://expense-tracker-2-28z4.onrender.com/home)

## ✨ Features

- **User Authentication:** Register and log in securely using Passport.js.
- **Email OTP Verification:** Verify email addresses during registration using OTP-based authentication.
- **Income Management:** Add money to your available balance and maintain transaction records.
- **Expense Tracking:** Add and manage expenditures with custom descriptions, amounts, and icons.
- **Interactive Dashboard:** View your available balance and visualize expenditure distribution through a pie chart.
- **Search and Sorting:** Search expenses by description and sort them by name or date.
- **Transaction History:** View and manage your recorded balance transactions.
- **Automated Monthly Allocation:** Automatically allocate a portion of the available balance to a health expenditure category.
- **Profile Management:** View and delete your account.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Backend | Node.js, Express.js |
| Frontend | EJS, HTML, CSS, JavaScript |
| Database | MongoDB, Mongoose |
| Authentication | Passport.js, Passport Local |
| Email Service | Nodemailer |
| OTP Verification | OTP Generator |
| Data Visualization | Chart.js |
| Scheduling | Node-Cron |
| Other Tools | Git, GitHub |

## 📂 Project Structure

```text
SpendWise/
│
├── config/
│   └── database.js
│
├── mail/
│   └── templates/
│
├── models/
│   ├── user.js
│   ├── expense.js
│   └── OTP.js
│
├── public/
│   └── css/
│
├── routes/
│   ├── user.js
│   ├── home.js
│   └── expense.js
│
├── utils/
│
├── views/
│   ├── ui/
│   ├── user/
│   └── includes/
│
├── middleware.js
├── index.js
├── package.json
└── .env
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Yuvrajj13/SpendWise.git
```

### 2. Navigate to the Project

```bash
cd SpendWise
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory and configure the following variables:

```env
PORT=3000
DATABASE_URL=your_mongodb_connection_string
SECRET=your_session_secret
MAIL_HOST=your_smtp_host
MAIL_USER=your_email
MAIL_PASS=your_email_app_password
```

Replace the placeholder values with your actual MongoDB connection string, session secret, and email SMTP credentials.

### 5. Start the Application

Development mode:

```bash
npm run dev
```

Production mode:

```bash
npm start
```

Open your browser and visit:

```text
http://localhost:3000
```

## 🔐 Environment Variables

Keep your `.env` file private. Never upload database credentials, email passwords, or session secrets to GitHub.

## 📌 Future Improvements

- Monthly and yearly expense reports.
- Budget planning and spending limits.
- Downloadable expense reports.
- Improved mobile responsiveness.
- Advanced financial analytics.

## 🙌 Acknowledgements

This project is adapted from the [Expense-Tracker repository](https://github.com/ayush462/Expense-Tracker). The project has been organized and presented under the SpendWise name.

---

**SpendWise – Track Your Money, Manage Your Future.**
