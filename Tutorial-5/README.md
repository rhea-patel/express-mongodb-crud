Node.js (Express) Tutorial-5
This is a Node.js tutorial project that demonstrates basic CRUD operations for managing user information.

To get started with the project, follow the instructions below.

##Prerequisites
Node.js (version v20.3.0)
npm (version 9.6.7)

##Installation
#Clone the repository from GitLab:
git clone https://git.cs.dal.ca/riyap/tutorials.git
#Navigate to the project directory:
cd tutorials
#Install the dependencies:
npm install
#Start the server:
node server.js
The server will start running on port 8080.

##API Endpoints
The following API endpoints are available: [1]

POST /add: Create a new user with an email and firstName. Send a JSON payload with the following properties:

email: The email address of the user.
firstName: The first name of the user.

PUT /update/:id: Update an existing user's email and firstName with the specified ID. Include the user ID in the URL parameter and send a JSON payload with the updated properties:

email: The updated email address of the user.
firstName: The updated first name of the user.

GET /users: Get all users' email and firstName.
GET /user/:id: Get a specific user's email and firstName with the specified ID. Include the user ID in the URL parameter.

##Testing with Postman
You can use Postman to test the API endpoints.
Here are some example requests:

#Create a new user:

Method: POST
URL: https://tutorial-5-911e.onrender.com/add
Body:
{
"email": "xvy@hotmail.com",
"firstName": "Nina"
}

#Update an existing user:
Method: PUT
URL: https://tutorial-5-911e.onrender.com/update/:id
Replace :id with the ID of the user you want to update.
Body:
{
"email": "updated@hotmail.com",
"firstName": "Mina"
}

#Get all users:
Method: GET
URL: https://tutorial-5-911e.onrender.com/users
#Get a specific user:
Method: GET
URL: https://tutorial-5-911e.onrender.com/user/:id
Replace :id with the ID of the user you want to retrieve.

##Contributer
Riya Patel
ry818465@dal.ca
B00930901

##References
[1] ‘Building requests’, Postman Learning Center. [Online]. Available: https://learning.postman.com/docs/sending-requests/requests/. [Accessed: 05-Jul-2023].
[2] ‘Express routing’, Expressjs.com. [Online]. Available: https://expressjs.com/en/guide/routing.html. [Accessed: 05-Jul-2023].
[3] ‘Express 5.x - API Reference’, Expressjs.com. [Online]. Available: https://expressjs.com/en/5x/api.html. [Accessed: 05-Jul-2023].
