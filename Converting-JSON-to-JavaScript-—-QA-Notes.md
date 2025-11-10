---

### 🧠 **Converting JSON to JavaScript — QA Notes**

* JSON (JavaScript Object Notation) is often used to **send and receive data** between a **client (browser)** and a **server**.
* Data from the server always comes as a **string**.
* To use it in JavaScript, you must **convert (parse)** it into an object.

---

**✅ Method:**

```javascript
JSON.parse()
```

* Converts a **JSON string → JavaScript object**.

---

**🧩 Example:**

```javascript
const json = '{"result": true, "count": 42}';
const obj = JSON.parse(json);

console.log(obj.count);  // Output: 42
console.log(obj.result); // Output: true
```

---

**💡 QA View:**

* Useful when **verifying API responses** in automation.
* `JSON.parse()` helps read and validate JSON data easily.
* Always make sure the JSON string is **valid** before parsing to avoid errors.

---

### 🧩 **Real-Time QA Use Case: Parsing API Response**

**Scenario:**
You are testing an API that returns **user details** in JSON format.
Your test script receives the API response as a **string**, and you need to **verify specific values** (like user ID, name, or status).

---

**Example API Response (from server):**

```json
'{"userId": 101, "name": "Amit", "status": "active"}'
```

---

**QA Automation Script:**

```javascript
// Received JSON string from API response
const response = '{"userId": 101, "name": "Amit", "status": "active"}';

// Convert (parse) JSON string into JavaScript object
const userData = JSON.parse(response);

// Now you can verify specific fields from the response
console.log(userData.userId);  // Output: 101
console.log(userData.name);    // Output: Amit
console.log(userData.status);  // Output: active

// ✅ QA validation (example checks)
if (userData.status === "active") {
  console.log("Test Passed: User is active.");
} else {
  console.log("Test Failed: User status mismatch.");
}
```

---

**💡 Why It’s Useful for QA:**

* Used in **API automation** (e.g., REST Assured, Postman, JavaScript-based test frameworks).
* Converts JSON responses into JavaScript objects for easy **data validation**.
* Helps in **assertions**, **reporting**, and **debugging** test results.

---


### Converting JSON to JavaScript — QA Notes

JSON (JavaScript Object Notation) is often used to send and receive data between a client (browser) and a server.
Data from the server always comes as a string.
To use it in JavaScript, you must convert (parse) it into an object.

**Method:**

`JSON.parse()`
Converts a JSON string into a JavaScript object.

**Example:**

```javascript
const json = '{"result": true, "count": 42}';
const obj = JSON.parse(json);

console.log(obj.count);   // Output: 42
console.log(obj.result);  // Output: true
```

**QA View:**

* Useful when verifying API responses in automation.
* `JSON.parse()` helps read and validate JSON data easily.
* Always make sure the JSON string is valid before parsing to avoid errors.

---

### Real-Time QA Use Case: Parsing API Response

**Scenario:**
You are testing an API that returns user details in JSON format.
Your test script receives the API response as a string, and you need to verify specific values (like user ID, name, or status).

**Example API Response (from server):**

```json
'{"userId": 101, "name": "Amit", "status": "active"}'
```

**QA Automation Script:**

```javascript
// Received JSON string from API response
const response = '{"userId": 101, "name": "Amit", "status": "active"}';

// Convert (parse) JSON string into JavaScript object
const userData = JSON.parse(response);

// Now you can verify specific fields from the response
console.log(userData.userId);   // Output: 101
console.log(userData.name);     // Output: Amit
console.log(userData.status);   // Output: active

// QA validation (example checks)
if (userData.status === "active") {
  console.log("Test Passed: User is active.");
} else {
  console.log("Test Failed: User status mismatch.");
}
```

**Why It’s Useful for QA:**

* Used in API automation tools like REST Assured, Postman, or JavaScript-based test frameworks.
* Converts JSON responses into JavaScript objects for easy data validation.
* Helps in assertions, reporting, and debugging test results.

---
