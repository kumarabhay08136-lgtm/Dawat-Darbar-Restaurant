# Dawat Darbar Restaurant Website

A responsive restaurant website built for **Dawat Darbar Restaurant**. This project includes a complete frontend and a simple Node.js + Express backend for handling table reservations.

The main purpose of this project is to provide customers with an easy way to explore the restaurant website and book a table online.

## Features

* Responsive restaurant website
* Modern and user-friendly interface
* Restaurant information and food-related sections
* Online table reservation form
* Backend API for handling reservations
* Form validation
* Reservation data storage
* View all reservations
* Delete reservations
* Health check API
* Mobile-friendly design

## Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend

* Node.js
* Express.js

### Data Storage

Currently, reservation data is stored in a JSON file:

```text
backend/data/reservations.json
```

This approach is suitable for a small project or demo application. For a production application, the storage system can be replaced with MongoDB, MySQL, or PostgreSQL.

## Project Structure

```text
Dawat-Darbar-Restaurant/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   ├── images/
│   └── .vscode/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── data/
│       └── reservations.json
│
└── README.md
```

## Backend API

### Create a Reservation

```text
POST /api/reservations
```

This API receives reservation details from the website and saves them to the server.

### Get All Reservations

```text
GET /api/reservations
```

This API returns all saved reservations.

### Delete a Reservation

```text
DELETE /api/reservations/:id
```

This API deletes a reservation using its ID.

### Check Server Status

```text
GET /api/health
```

This API can be used to check whether the server is running properly.

## Installation and Setup

First, clone or download the project.

Then open a terminal inside the project folder and go to the backend directory:

```bash
cd backend
```

Install the required dependencies:

```bash
npm install
```

Start the server:

```bash
npm start
```

After the server starts successfully, open the following address in your browser:

```text
http://localhost:5000
```

The backend server also serves the frontend files, so there is no need to run a separate frontend server.

## How the Reservation System Works

1. The user opens the Dawat Darbar Restaurant website.
2. The user fills in the table reservation form.
3. JavaScript sends the form data to the backend API.
4. The Express server validates the received data.
5. The reservation is saved in `reservations.json`.
6. The user receives a response based on the reservation request.

## Improvements Made

During the development of this project, several issues were fixed:

* Removed invalid markdown code accidentally placed inside the HTML file.
* Fixed CSS syntax errors.
* Corrected mismatched HTML and CSS class names.
* Fixed invalid CSS property values.
* Connected the reservation form with the backend API.
* Improved the responsive layout for smaller screens.
* Added and improved the footer section.
* Added backend validation for reservation requests.

## Future Improvements

Some features that can be added in the future:

* MongoDB database integration
* Admin dashboard
* User authentication
* Online food ordering
* Payment gateway integration
* Email confirmation for reservations
* SMS or WhatsApp booking notifications
* Reservation status management
* Better image and menu management

## Author

**Abhay Kumar**

Web Development Project

same images 

![alt text](<Screenshot 2026-08-25 113510.png>)
![alt text](<Screenshot 2026-08-25 113531.png>)
![alt text](<Screenshot 2026-08-25 113543.png>)
![alt text](<Screenshot 2026-08-25 113606.png>)
![alt text](<Screenshot 2026-08-25 113618.png>)


