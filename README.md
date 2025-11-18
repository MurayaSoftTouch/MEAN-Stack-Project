# MEAN Stack Book Register Web App Deployment on AWS EC2 (Ubuntu)

## 📘 Project Overview

This project demonstrates how to deploy a **MEAN Stack (MongoDB, Express.js, AngularJS, Node.js)** application on an **AWS EC2 instance** running Ubuntu.  
The web application is a **Simple Book Register System** that allows users to manage a collection of books with CRUD (Create, Read, Update, Delete) functionality.

---

## 🏗️ Project Architecture

**Tech Stack:**
- **Frontend:** AngularJS  
- **Backend:** Node.js + Express.js  
- **Database:** MongoDB  
- **Hosting Environment:** AWS EC2 (Ubuntu)

---

## 🚀 Deployment Steps

### 1️⃣ Launch and Configure EC2 Instance
- Log in to your **AWS Management Console**.
- Launch a new **EC2 instance** running **Ubuntu**.
- Configure **security groups** to allow inbound traffic for:
  - SSH (port 22)
  - HTTP (port 80 or your app port)
  - Custom ports if needed (e.g., 4200 for Angular, 3000 for Node.js)

### 2️⃣ Connect to the EC2 Instance
```bash
ssh -i your-key.pem ubuntu@<your-ec2-public-ip>
```
<img width="1264" height="603" alt="Screen Shot 2025-10-10 at 20 31 01" src="https://github.com/user-attachments/assets/dd5737d5-c61c-4812-8cd6-149d0f61b5dd" />


### 3️⃣ Install Node.js and npm
```bash
sudo apt update
sudo apt install -y nodejs npm
node -v
npm -v
```
<img width="923" height="652" alt="Screen Shot 2025-10-10 at 17 40 15" src="https://github.com/user-attachments/assets/28120ca8-19c6-4f99-8e8d-1cbd592285ea" />


### 4️⃣ Install and Configure MongoDB
```bash
sudo apt install -y mongodb
sudo systemctl start mongodb
sudo systemctl enable mongodb
```

Verify MongoDB is running:
```bash
sudo systemctl status mongodb
```

<img width="972" height="714" alt="Screen Shot 2025-10-10 at 17 48 46" src="https://github.com/user-attachments/assets/65146583-5c29-4072-b24a-03ab6e2b642b" />


### 5️⃣ Setup Express.js Server and Routes
Inside your project directory (`Books/apps/routes.js`):
```javascript
const express = require("express");
const router = express.Router();
const Book = require("../models/book");

router.get("/", async (req, res) => {
  const books = await Book.find();
  res.json(books);
});

router.post("/", async (req, res) => {
  const book = new Book(req.body);
  await book.save();
  res.json(book);
});

module.exports = router;
```

---

### 6️⃣ Install Dependencies
```bash
npm install express mongoose body-parser cors
```

<img width="785" height="764" alt="Screen Shot 2025-10-10 at 17 54 25" src="https://github.com/user-attachments/assets/8cb570fa-ffb4-41ce-b2ee-65b2e506becf" />


### 7️⃣ Run the Node.js Server
```bash
node server.js
```
Your Express server should now be running on the specified port (default: `3300`).


### 8️⃣ Connect Angular Frontend to Backend
In your **AngularJS** application, configure API routes to point to your backend server (e.g., `http://<your-ec2-public-ip>:3300/api/books`).

<img width="1280" height="756" alt="Screen Shot 2025-10-10 at 19 43 27" src="https://github.com/user-attachments/assets/01561139-e007-4293-8ea5-6cab64657c27" />

