# Database Task - REST API with MongoDB

 Project Description-

This project is a backend REST API built using Node.js, Express, and MongoDB with Mongoose.  
It allows you to create, read, update, and delete posts in a MongoDB database.  

---

## Prerequisites

Node.js installed
NPM installed
MongoDB Atlas account (or local MongoDB)
Postman or any API testing tool

---

Project Setup:

1. Clone the repository:
git 

2. Navigate to the project folder:

cd database-task


3. Install dependencies:

npm install


4. Create a .env file in the root directory with the following content:

MONGO_URI=your_mongodb_connection_string
PORT=5000


Note: Do not commit .env to GitHub.

5. Start the server:

npm run dev


Server will run at http://localhost:5000

MongoDB connection should show:  MongoDB connected

---

Testing with Postman

Add Posts:

Use POST /addPosts with sample JSON data.

Check the response to see the _id of the newly created post.

View Posts:

Use GET /getPosts to fetch all posts.

Update a Post:

Use PATCH /post/:id with _id from GET response and updated data.

Delete a Post:

Use DELETE /delPosts/:id with _id from GET response.

Verify in MongoDB Atlas:

Check the posts collection to confirm the data changes.

