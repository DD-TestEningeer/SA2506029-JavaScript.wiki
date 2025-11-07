---

# **JavaScript String and Array Methods – QA Tester Notes**

---

## 🧩 **String Methods**

---

### **1. charAt()**

* **Description:** Returns the character at the specified index.
* **Use Case:** Validate or extract a specific character from a string.
* **Example:**

  ```javascript
  let username = "tester123";
  console.log(username.charAt(0)); // Output: t
  ```

---

### **2. concat()**

* **Description:** Joins two or more strings.
* **Use Case:** Combine dynamic values like URLs or identifiers.
* **Example:**

  ```javascript
  let base = "https://testsite.com";
  let path = "/login";
  let url = base.concat(path);
  console.log(url); // Output: https://testsite.com/login
  ```

---

### **3. replace()**

* **Description:** Replaces a part of the string with another value.
* **Use Case:** Modify test data or clean up extracted text.
* **Example:**

  ```javascript
  let message = "Order ID: 12345";
  let updated = message.replace("Order ID: ", "");
  console.log(updated); // Output: 12345
  ```

---

### **4. split()**

* **Description:** Splits a string into an array based on a separator.
* **Use Case:** Handle comma-separated or API-returned text data.
* **Example:**

  ```javascript
  let data = "John,Jane,Mike";
  let names = data.split(",");
  console.log(names); // Output: ["John", "Jane", "Mike"]
  ```

---

### **5. toLowerCase()**

* **Description:** Converts a string to lowercase.
* **Use Case:** Case-insensitive text comparison.
* **Example:**

  ```javascript
  let status = "PASSED";
  console.log(status.toLowerCase()); // Output: passed
  ```

---

### **6. toUpperCase()**

* **Description:** Converts a string to uppercase.
* **Use Case:** Standardize data for validation.
* **Example:**

  ```javascript
  let status = "failed";
  console.log(status.toUpperCase()); // Output: FAILED
  ```

---

### **7. trim()**

* **Description:** Removes spaces from both ends of a string.
* **Use Case:** Clean user input or UI text before checking it.
* **Example:**

  ```javascript
  let input = "   Test Passed   ";
  console.log(input.trim()); // Output: Test Passed
  ```

---

### **8. includes()**

* **Description:** Checks if a string contains a specific word or phrase.
* **Use Case:** Validate expected text is present in response or message.
* **Example:**

  ```javascript
  let text = "Execution completed successfully";
  console.log(text.includes("successfully")); // Output: true
  ```

---

## 🧮 **Array Methods**

---

### **1. push()**

* **Description:** Adds an element to the end of an array.
* **Use Case:** Collect test results or values dynamically.
* **Example:**

  ```javascript
  let results = ["Passed", "Failed"];
  results.push("Skipped");
  console.log(results); // Output: ["Passed", "Failed", "Skipped"]
  ```

---

### **2. unshift()**

* **Description:** Adds an element to the beginning of an array.
* **Use Case:** Insert high-priority data or prepend values.
* **Example:**

  ```javascript
  let tests = ["Test2", "Test3"];
  tests.unshift("Test1");
  console.log(tests); // Output: ["Test1", "Test2", "Test3"]
  ```

---

### **3. pop()**

* **Description:** Removes the last element of an array.
* **Use Case:** Clean up or remove unwanted last test data.
* **Example:**

  ```javascript
  let queue = ["Job1", "Job2", "Job3"];
  queue.pop();
  console.log(queue); // Output: ["Job1", "Job2"]
  ```

---

### **4. shift()**

* **Description:** Removes the first element of an array.
* **Use Case:** Remove the first executed or processed test case.
* **Example:**

  ```javascript
  let tasks = ["Setup", "Run", "Validate"];
  tasks.shift();
  console.log(tasks); // Output: ["Run", "Validate"]
  ```

---

### **5. splice()**

* **Description:** Removes or replaces elements from a specific index.
* **Use Case:** Delete a failed test entry or modify a specific index.
* **Example:**

  ```javascript
  let tests = ["Login", "Dashboard", "Logout"];
  tests.splice(1, 1); // Remove element at index 1
  console.log(tests); // Output: ["Login", "Logout"]
  ```

---

### **6. length**

* **Description:** Returns the number of elements in an array.
* **Use Case:** Validate total number of records or results.
* **Example:**

  ```javascript
  let logs = ["Start", "Run", "End"];
  console.log(logs.length); // Output: 3
  ```

---

### **7. includes() (Array version)**

* **Description:** Checks if an array contains a certain element.
* **Use Case:** Confirm expected values exist in an array of results.
* **Example:**

  ```javascript
  let roles = ["Admin", "Tester", "Viewer"];
  console.log(roles.includes("Tester")); // Output: true
  ```

---

### **8. forEach()**

* **Description:** Executes a function once for each array element.
* **Use Case:** Iterate through test results or list of values.
* **Example:**

  ```javascript
  let steps = ["Open App", "Login", "Validate Page"];
  steps.forEach((step) => {
    console.log("Executing Step:", step);
  });
  ```

---
