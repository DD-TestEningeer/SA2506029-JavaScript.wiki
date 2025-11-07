# **JavaScript Assignments – QA Team Notes**

---

## **Assignment 1: Factorial Calculator**

### **Task:**

Write a function to calculate the **factorial** of a given number.
A factorial of a number `n` is the product of all positive integers less than or equal to `n`.
*(Example: 5! = 5 × 4 × 3 × 2 × 1 = 120)*

### **Code Example:**

```javascript
function factorial(num) {
  let result = 1;
  for (let i = 1; i <= num; i++) {
    result *= i;
  }
  return result;
}

console.log(factorial(5)); // Output: 120
```

### **QA Note:**

This logic is useful when verifying mathematical functions or validating backend calculations.

---

## **Assignment 2: Array Sum**

### **Task:**

Write a function to calculate the **sum of all elements** in an array.

### **Code Example:**

```javascript
function arraySum(arr) {
  let sum = 0;
  for (let i = 0; i < arr.length; i++) {
    sum += arr[i];
  }
  return sum;
}

console.log(arraySum([10, 20, 30])); // Output: 60
```

### **QA Note:**

This is commonly used in test cases where you need to verify totals (e.g., total price, total marks, etc.).

---

## **Assignment 3: Find the Largest Number**

### **Task:**

Write a function to find the **largest number** in an array.

### **Code Example:**

```javascript
function findLargest(arr) {
  let largest = arr[0];
  for (let i = 1; i < arr.length; i++) {
    if (arr[i] > largest) {
      largest = arr[i];
    }
  }
  return largest;
}

console.log(findLargest([4, 7, 2, 9, 1])); // Output: 9
```

### **QA Note:**

Useful in test scenarios like verifying highest scores, maximum limits, or ranking systems.

---

## **Assignment 4: Count Vowels in a String**

### **Task:**

Write a function to **count the number of vowels** (a, e, i, o, u) in a given string.

### **Code Example:**

```javascript
function countVowels(str) {
  let count = 0;
  const vowels = "aeiouAEIOU";
  for (let char of str) {
    if (vowels.includes(char)) {
      count++;
    }
  }
  return count;
}

console.log(countVowels("Automation Testing")); // Output: 7
```

### **QA Note:**

Helps understand string traversal and validation — useful when verifying text input or content filters.

---

## **Assignment 5: Count the Number of Words in a String**

### **Task:**

Write a function to **count how many words** are in a given string.

### **Code Example:**

```javascript
function countWords(str) {
  const words = str.trim().split(/\s+/);
  return words.length;
}

console.log(countWords("JavaScript is fun to learn")); // Output: 5
```

### **QA Note:**

This is practical for validating text fields, sentence inputs, and data formatting during automation testing.

---

