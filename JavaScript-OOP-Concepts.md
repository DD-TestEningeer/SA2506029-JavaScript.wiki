<html>
<body>
<hr>
<h1><strong>JavaScript OOP Concepts – QA Team Notes</strong></h1>
<hr>
<h2><strong>1. Encapsulation</strong></h2>
<h3><strong>Definition:</strong></h3>
<p>Encapsulation means <strong>bundling data (variables)</strong> and <strong>methods (functions)</strong> into a single unit — usually a <strong>class</strong> — and controlling how they’re accessed or modified.</p>
<p>In simple terms: <strong>Hide the internal details and expose only what’s needed</strong>.</p>
<h3><strong>Use in QA Automation:</strong></h3>
<ul>
<li>
<p>Helps create <strong>reusable page objects</strong> or <strong>API utility classes</strong>.</p>
</li>
<li>
<p>Keeps your test data and operations secure and organized.</p>
</li>
<li>
<p>Prevents accidental modification of internal values.</p>
</li>
</ul>
<h3><strong>Example:</strong></h3>
<pre><code class="language-javascript">class LoginPage {
  #username;  // private variable
  #password;  // private variable

  setCredentials(user, pass) {
    this.#username = user;
    this.#password = pass;
  }

  login() {
    console.log(`Logging in with: ${this.#username}`);
  }
}

const login = new LoginPage();
login.setCredentials("qaUser", "pass123");
login.login(); // Output: Logging in with: qaUser
</code></pre>
<h3><strong>QA Insight:</strong></h3>
<p>Encapsulation helps testers design <strong>Page Object Models (POM)</strong> where elements and actions are protected and reusable.</p>
<hr>
<h2><strong>2. Inheritance</strong></h2>
<h3><strong>Definition:</strong></h3>
<p>Inheritance allows one class to <strong>acquire properties and methods of another class</strong>.<br>
The child (derived) class can reuse or extend functionality from the parent (base) class.</p>
<h3><strong>Use in QA Automation:</strong></h3>
<ul>
<li>
<p>Commonly used in <strong>base test setups</strong>, <strong>utility classes</strong>, or <strong>page inheritance</strong>.</p>
</li>
<li>
<p>Reduces duplication by keeping shared code in a parent class.</p>
</li>
</ul>
<h3><strong>Example:</strong></h3>
<pre><code class="language-javascript">class BasePage {
  navigateTo(url) {
    console.log(`Navigating to: ${url}`);
  }
}

class LoginPage extends BasePage {
  login() {
    console.log("Performing login...");
  }
}

const login = new LoginPage();
login.navigateTo("https://testsite.com");
login.login();
</code></pre>
<h3><strong>QA Insight:</strong></h3>
<p>You can define common functions like navigation, setup, and teardown in a <strong>BasePage</strong> class — then let other pages reuse them via inheritance.</p>
<hr>
<h2><strong>3. Polymorphism</strong></h2>
<h3><strong>Definition:</strong></h3>
<p>Polymorphism means <strong>“many forms”</strong> — the same method name can perform <strong>different behaviors</strong> depending on the context.</p>
<h3><strong>Use in QA Automation:</strong></h3>
<ul>
<li>
<p>Allows <strong>reusability</strong> of function names for different test scenarios.</p>
</li>
<li>
<p>Makes test code flexible and easier to maintain.</p>
</li>
</ul>
<h3><strong>Example:</strong></h3>
<pre><code class="language-javascript">class Report {
  generate() {
    console.log("Generating basic report...");
  }
}

class DetailedReport extends Report {
  generate() {
    console.log("Generating detailed report with test data...");
  }
}

const basic = new Report();
const detailed = new DetailedReport();

basic.generate();     // Output: Generating basic report...
detailed.generate();  // Output: Generating detailed report with test data...
</code></pre>
<h3><strong>QA Insight:</strong></h3>
<p>You can override methods for <strong>different environments</strong> or <strong>report formats</strong> (e.g., HTML, JSON, CSV) while keeping the same method name like <code inline="">generateReport()</code>.</p>
<hr>
<h2><strong>4. Abstraction</strong></h2>
<h3><strong>Definition:</strong></h3>
<p>Abstraction means <strong>hiding complex implementation details</strong> and <strong>showing only essential features</strong>.<br>
It focuses on <strong>what</strong> an object does, not <strong>how</strong> it does it.</p>
<h3><strong>Use in QA Automation:</strong></h3>
<ul>
<li>
<p>Used in <strong>framework design</strong> to hide complex test setup logic from testers.</p>
</li>
<li>
<p>Helps create clean, readable test scripts that focus on behavior, not implementation.</p>
</li>
</ul>
<h3><strong>Example:</strong></h3>
<pre><code class="language-javascript">class TestExecution {
  runTest() {
    this.setup();
    this.execute();
    this.cleanup();
  }

  setup() {
    console.log("Setting up test environment...");
  }

  execute() {
    console.log("Executing test case...");
  }

  cleanup() {
    console.log("Cleaning up after test...");
  }
}

const test = new TestExecution();
test.runTest();
</code></pre>
<h3><strong>QA Insight:</strong></h3>
<p>Abstraction allows QA teams to create <strong>high-level test methods</strong> (like <code inline="">runTest()</code> or <code inline="">verifyLogin()</code>) that hide complex logic — making test scripts simpler for new team members.</p>
<hr>
<h2><strong>💡 Summary for QA Engineers</strong></h2>

Concept | Meaning | QA Benefit
-- | -- | --
Encapsulation | Hide data & methods inside a class | Keeps test data and locators secure
Inheritance | Reuse functionality from parent classes | Avoids duplicate setup and utilities
Polymorphism | One method, many behaviors | Flexible and extensible test logic
Abstraction | Show only essentials, hide details | Simplifies test scripts and improves readability


<hr>
</body>
</html>