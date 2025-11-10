---

### 🧠 **Prototype in JavaScript — QA Notes**

* JavaScript uses **prototype-based inheritance**, meaning objects can share methods and properties through a common prototype.
* Every **function** in JavaScript automatically has a **`prototype` property**.
* This helps avoid **creating multiple copies** of the same function in memory.
* Using prototype, all objects created from a function can **reuse the same methods**.

---

**✅ Syntax:**

```javascript
FunctionName.prototype.methodName = function() {
  // code
};
```

---

**🧩 Example:**

```javascript
function User(name) {
  this.name = name;
}

User.prototype.greet = function() {
  console.log("Hello " + this.name);
};

let u1 = new User("Amit");
let u2 = new User("Priya");

u1.greet(); // Hello Amit
u2.greet(); // Hello Priya
```

---

**💡 QA View:**

* Saves memory when creating many test objects (e.g., multiple users).
* Good for **reusable test functions**.
* Avoids redundancy — one method shared by all test objects.

---
