# 📦 HTTP Components: Status Codes, Headers, and Cookies

---

## 🧠 Introduction

In HTTP communication, the request–response cycle is supported by several important components that help define how data is transferred, interpreted, and managed between the client (browser) and server.

Among these, **status codes**, **headers**, and **cookies** play a crucial role in making web communication structured, informative, and state-aware.

---

# 📊 1. HTTP Status Codes

## 🧠 What are Status Codes?

HTTP status codes are numeric values sent by the server in the response to indicate the result of a client's request. They help the browser understand whether the request was successful, failed, or requires further action.

---

## 🔢 Categories of Status Codes

### 🟢 2xx – Success

These indicate that the request was successfully processed.

- **200 OK** → Request successful  
- **201 Created** → New resource created  

---

### 🟡 3xx – Redirection

These indicate that the client needs to take additional action to complete the request.

- **301 Moved Permanently** → Resource moved permanently  
- **302 Found (Temporary Redirect)** → Resource temporarily moved  

---

### 🔴 4xx – Client Errors

These indicate that there was an issue with the request sent by the client.

- **400 Bad Request** → Invalid request  
- **401 Unauthorized** → Authentication required  
- **403 Forbidden** → Access denied  
- **404 Not Found** → Resource does not exist  

---

### 💥 5xx – Server Errors

These indicate that the server failed to process a valid request.

- **500 Internal Server Error** → General server failure  
- **503 Service Unavailable** → Server is down or overloaded  

---

## 🧠 Key Insight

Status codes help the browser decide how to respond to a request, such as displaying a page, redirecting, or showing an error.

---

# 📦 2. HTTP Headers

## 🧠 What are Headers?

Headers are metadata that provide additional information about the request or response. They are not the actual data but describe how the data should be handled.

---

## 🔹 Types of Headers

### 📤 Request Headers (sent by client)

These provide information about the request.

- **Host** → Specifies the server domain  
- **User-Agent** → Information about the browser/client  
- **Accept** → Specifies the expected data format  

---

### 📥 Response Headers (sent by server)

These provide information about the response.

- **Content-Type** → Type of data returned (HTML, JSON, etc.)  
- **Content-Length** → Size of the response  
- **Set-Cookie** → Sends cookies to the browser  

---

## 🧠 Key Insight

Headers control how data is processed, interpreted, and handled during communication.

---

# 🍪 3. Cookies

## 🧠 Why Cookies are Needed

HTTP is a stateless protocol, which means the server does not remember previous interactions with the client.

Cookies solve this problem by allowing the server to identify the client across multiple requests.

---

## 🍪 What is a Cookie?

A cookie is a small piece of data stored in the browser and automatically sent with every request to the server.

---

## 🔄 How Cookies Work

### 1. Server sends cookie

When a user interacts with a website (e.g., logs in), the server sends a cookie using the response header:

Set-Cookie: sessionId=abc123  

---

### 2. Browser stores cookie

The browser saves the cookie locally.

---

### 3. Browser sends cookie back

For every future request to the same server, the browser includes the cookie:

Cookie: sessionId=abc123  

---

## 🧠 Result

The server can now recognize the user and maintain session-related information such as login state.

---

## 🔥 Real-Life Example

When you log into a website:

1. Server creates a session ID  
2. Sends it as a cookie  
3. Browser stores it  
4. Every request sends the cookie  
5. Server identifies you using that session ID  

---

## 🧠 Key Insight

Cookies make stateless HTTP behave like a stateful system by maintaining user identity across requests.

---

# 📌 Final Summary

- **Status Codes** → Tell what happened to the request  
- **Headers** → Provide metadata about request/response  
- **Cookies** → Maintain state and identify users  

Together, these components make HTTP communication structured, efficient, and user-friendly.

---# 🌐 REST API Principles

---

## 🧠 Introduction

REST (Representational State Transfer) is a set of architectural principles used to design APIs that communicate over HTTP. REST APIs allow clients such as browsers or mobile applications to interact with servers in a structured and standardized way.

It is widely used in modern web development because it is simple, scalable, and based on existing HTTP protocols.

---

## 🔍 What is an API?

An API (Application Programming Interface) is a way for two systems to communicate with each other.

For example:
- Frontend ↔ Backend
- Mobile App ↔ Server

The API acts as a bridge between the client and the server.

---

## 📦 Resources in REST

In REST, everything is treated as a resource.

A resource is any data or object stored on the server, such as:
- Users
- Products
- Orders

Each resource is identified using a URL.

Examples:
- /users
- /products
- /orders

---

## 🚀 HTTP Methods in REST

REST APIs use HTTP methods to perform actions on resources.

- GET → Retrieve data
- POST → Create new data
- PUT → Update existing data
- DELETE → Remove data

Examples:

GET /users → Fetch all users  
POST /users → Create a new user  
DELETE /users/1 → Delete user with ID 1  

---

## 🧠 REST Principles

### 1. Stateless

Each request must contain all the information needed to process it. The server does not remember previous requests.

---

### 2. Client-Server Separation

The client handles the user interface, while the server handles data and business logic. This separation allows both to evolve independently.

---

### 3. Resource-Based URLs

REST APIs use nouns (resources) in URLs instead of verbs.

Correct:
- /users

Incorrect:
- /getUsers

---

### 4. Use of HTTP Methods

Actions should be defined using HTTP methods, not in the URL.

Correct:
- GET /users
- DELETE /users/1

Incorrect:
- GET /deleteUser

---

### 5. Use of Status Codes

REST APIs use HTTP status codes to indicate the result of a request.

Examples:
- 200 → Success
- 201 → Created
- 404 → Not Found
- 500 → Server Error

---

### 6. Data Representation

Data is usually sent in JSON format.

Example:

{
  "name": "Rahul"
}

---

## 🔥 Real-Life Example

When a user signs up on a website:

1. Client sends POST /users with user data
2. Server processes the request
3. Server stores the data in database
4. Server responds with 201 Created and user details

---

## 📌 Final Summary

REST APIs use HTTP methods to interact with resources in a stateless manner. They follow principles like client-server separation, resource-based URLs, and proper use of status codes to ensure scalable and maintainable communication.

---