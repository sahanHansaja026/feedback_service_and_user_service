

# User & Feedback Services

This repository contains two REST-based services built using **WSO2 Micro Integrator**:

* **User Service**
* **Feedback Service**

These services demonstrate a simple microservices-based architecture with API communication.

---

## Features

* Create and manage users
* Submit and manage feedback
* RESTful API design
* Microservices architecture using WSO2

---

## Tech Stack

* WSO2 Micro Integrator
* REST APIs
* Postman (API testing)
* VS Code

---

## API Endpoints

### User Service

* **POST /users**
  Create a new user

* **GET /users**
  Retrieve all users

---

### Feedback Service

* **POST /feedback**
  Submit feedback

* **GET /feedback**
  Retrieve all feedback

---

## Project Structure

```
/user-service
/feedback-service
/docs
```

---

## How to Run

1. Install WSO2 Micro Integrator
2. Import the project
3. Start the server
4. Use Postman to test APIs

---

## Testing

Use **Postman** to test endpoints:

* Send JSON requests
* Verify responses
* Check API behavior

---

## Example Request

```json
POST /users

{
  "name": "John Doe",
  "email": "john@example.com"
}
```

---

## Conclusion

This project demonstrates how to build and integrate **User and Feedback APIs** using WSO2 in a simple microservices architecture.

---

