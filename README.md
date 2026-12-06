# CST3144 – After-School Activities Web Application

## Project Overview

This project is an After-School Activities booking application developed using Vue.js, Node.js, Express.js and MongoDB Atlas.

Users can browse lessons, search and sort activities, find lessons by teacher, add lessons to a shopping cart and submit orders.

## 1. Frontend – Vue.js

**GitHub Repository:**  
https://github.com/checongwong-cell/coursework-CST3144

**Live Website – GitHub Pages:**  
https://checongwong-cell.github.io/coursework-CST3144/

The frontend provides:
- Lesson listings and images.
- Search by subject, location, price and available spaces.
- Sorting by subject, location, price and spaces, in ascending and descending order.
- Teacher selection and filtering of associated lessons.
- Shopping cart and lesson removal.
- Customer details validation and checkout.

## 2. Backend – Node.js and Express.js

**GitHub Repository:**  
https://github.com/checongwong-cell/M01083489-server

**Live Backend – Render:**  
https://m01083489-server.onrender.com/

**GET All Lessons API:**  
https://m01083489-server.onrender.com/lessons

The backend provides REST API functionality for retrieving lessons, searching lessons, managing teachers, creating orders, updating lesson attributes and calculating lesson enrolment.

## 3. Database – MongoDB Atlas

MongoDB Atlas is used to store the application's data in the following collections:

- `lessons`
- `orders`
- `teachers`

The backend connects to MongoDB using the native MongoDB Node.js driver.

The exported database collections are included in the submission.

## 4. API Testing – Postman

Postman was used to test the backend REST API endpoints, including GET, POST and PUT requests.

The exported Postman collection is included in the submission.

## 5. Technologies Used

- Vue.js
- JavaScript
- HTML
- CSS
- Node.js
- Express.js
- MongoDB Atlas
- Native MongoDB Node.js Driver
- REST API
- Postman
- GitHub
- GitHub Pages
- Render
