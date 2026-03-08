# 🌍 WanderLust – Travel Listing Web Application

WanderLust is a **full-stack travel listing platform** where users can explore travel destinations, create their own property listings, upload images, and leave reviews.
The application provides an interactive interface for discovering unique stays and sharing travel experiences.

🔗 **Live Demo:**
https://wanderlust-ve99.onrender.com

🔗 **GitHub Repository:**
https://github.com/abhishekp-786/wanderLust

---

# 📖 Project Overview

WanderLust is a **full-stack web application inspired by modern accommodation platforms**.
Users can browse travel listings, view detailed information about locations, and interact with the platform by adding reviews or creating their own listings.

The application follows the **MVC architecture** and implements **RESTful routing**, authentication, image upload, and map integration.

This project demonstrates how to build and deploy a **complete production-ready web application** using Node.js, Express, and MongoDB.

---

# 🚀 Features

* 🔐 **User Authentication**

  * Signup / Login / Logout using Passport.js

* 🏠 **Listing Management**

  * Create new listings
  * Edit listings
  * Delete listings
  * View detailed listing information

* 🖼 **Image Upload**

  * Upload listing images using Cloudinary and Multer

* 🗺 **Location Mapping**

  * Interactive maps using Mapbox

* ⭐ **Review System**

  * Users can add reviews and ratings for listings

* 🛡 **Authorization**

  * Only listing owners can edit or delete their listings

* ⚡ **Flash Messages**

  * Real-time feedback messages for user actions

* 📱 **Responsive UI**

  * Clean and responsive interface using Bootstrap

---

# 🛠 Tech Stack

## Frontend

* HTML5
* CSS3
* JavaScript
* EJS (Embedded JavaScript Templates)
* Bootstrap

## Backend

* Node.js
* Express.js

## Database

* MongoDB
* Mongoose ODM

## Authentication

* Passport.js
* Express Session

## Cloud Services

* Cloudinary (image storage)
* Mapbox (maps and location services)

## Deployment

* Render

---

# 📂 Project Structure

```
wanderlust
│
├── controllers
│   ├── listings.js
│   ├── reviews.js
│   └── users.js
│
├── models
│   ├── listing.js
│   ├── review.js
│   └── user.js
│
├── routes
│   ├── listing.js
│   ├── review.js
│   └── user.js
│
├── public
│   ├── CSS
│   └── js
│
├── views
│   ├── listings
│   ├── users
│   └── includes
│
├── utils
│
├── middleware.js
├── cloudConfig.js
├── schema.js
├── app.js
├── package.json
└── .gitignore
```

---

# ⚙️ Installation and Setup

### 1️⃣ Clone the Repository

```
git clone https://github.com/abhishekp-786/wanderLust.git
```

---

### 2️⃣ Navigate to the Project Folder

```
cd wanderLust
```

---

### 3️⃣ Install Dependencies

```
npm install
```

---

### 4️⃣ Create Environment Variables

Create a `.env` file in the root directory and add the following variables:

```
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_KEY=
CLOUDINARY_SECRET=

MAPBOX_TOKEN=

DB_URL=

SESSION_SECRET=
```

---

### 5️⃣ Start the Application

```
node app.js
```

or with nodemon

```
nodemon app.js
```

---

# 🌐 Deployment

The application is deployed on **Render**.

Live Website:

https://wanderlust-ve99.onrender.com

---

# 📸 Screenshots

You can add screenshots here to showcase your application.

Example:

```
![Homepage](screenshots/homepage.png)


```

---

# 🔐 Security Features

* Password authentication using Passport.js
* Protected routes with middleware
* Environment variables for sensitive credentials
* Input validation and error handling

---

# 🚀 Future Improvements

* 🔎 Search and filter listings
* ❤️ Wishlist / favorites feature
* 💳 Payment gateway integration
* 📅 Booking system
* 📱 Improved mobile UI

---

# 👨‍💻 Author

**Abhishek Kumar Prajapati**

GitHub:
https://github.com/abhishekp-786

---

# ⭐ Support

If you like this project, please consider giving it a **star ⭐ on GitHub**.
