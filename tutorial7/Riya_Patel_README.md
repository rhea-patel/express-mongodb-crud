**CRUD App with Express and MongoDB**

This is a simple CRUD (Create, Read, Update, Delete) application built using Express.js and MongoDB. The app allows you to manage user data through RESTful API endpoints.

1. **Clone the repository:**

git clone https://git.cs.dal.ca/riyap/tutorials.git

cd tutorial7

2. **Install dependencies:**

npm install 

3. **Set up MongoDB Atlas:**

Before running the app, make sure you have set up a MongoDB Atlas cluster and obtained the connection URI. Replace the uri variable in server.js with your MongoDB Atlas connection URI.

4. **Run the application:**

npm start 

The server will start running on <http://localhost:8080>.

Deployed URL: [https://t7-g5du.onrender.com](https://t7-g5du.onrender.com/)

**Endpoints**

1. **GET All Users**
   1. Endpoint: **/users**
   1. Description: Retrieve all users from the database.
   1. Method: GET
   1. Response: JSON array containing all users.
1. **GET User by ID**
   1. Endpoint: **/user/:id**
   1. Description: Retrieve a single user by their unique ID.
   1. Method: GET
   1. Parameters:
      1. **id** (URL parameter) - The ID of the user to retrieve.
   1. Response: JSON object containing the user details.
1. **POST Add New User**
   1. Endpoint: **/add**
   1. Description: Add a new user to the database.
   1. Method: POST
   1. Request Body: JSON object containing the following properties:
      1. **email** (string) - Email address of the user.
      1. **firstName** (string) - First name of the user.
   1. Response: JSON object with a success message.
1. **PUT Update User by ID**
   1. Endpoint: **/update/:id**
   1. Description: Update user details by their unique ID.
   1. Method: PUT
   1. Parameters:
      1. **id** (URL parameter) - The ID of the user to update.
   1. Request Body: JSON object containing the following properties (at least one is required):
      1. **email** (string) - New email address of the user.
      1. **firstName** (string) - New first name of the user.
   1. Response: JSON object with a success message.
1. **DELETE User by ID**
   1. Endpoint: **/delete/:id**
   1. Description: Delete a user from the database by their unique ID.
   1. Method: DELETE
   1. Parameters:
      1. **id** (URL parameter) - The ID of the user to delete.
   1. Response: JSON object with a success message.

