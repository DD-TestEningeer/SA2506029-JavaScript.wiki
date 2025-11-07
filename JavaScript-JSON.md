<html>
<body>
<h1><strong>JavaScript JSON – QA Team Notes</strong></h1>
<hr>
<h2><strong>What is JSON?</strong></h2>
<p><strong>JSON (JavaScript Object Notation)</strong> is a lightweight format used for <strong>data exchange</strong> between a client (like a web browser or automation script) and a web server.</p>
<p>In QA automation, JSON is <strong>commonly used in API responses</strong> and <strong>test data files</strong>.</p>
<hr>
<h2><strong>Common Use of JSON in QA Testing</strong></h2>
<ul>
<li>
<p>When receiving data from an API or web server, the data is usually in <strong>string format</strong>.</p>
</li>
<li>
<p>To work with it in JavaScript (e.g., verify values), it must be converted into an <strong>object</strong> using <code inline="">JSON.parse()</code>.</p>
</li>
</ul>
<hr>
<h2><strong>1. JSON.parse()</strong></h2>
<h3><strong>Purpose:</strong></h3>
<p><code inline="">JSON.parse()</code> converts (parses) a JSON-formatted string into a JavaScript object.<br>
Once parsed, you can access and verify values easily in your tests.</p>
<hr>
<h3><strong>Syntax:</strong></h3>
<pre><code class="language-javascript">JSON.parse(text)
</code></pre>
<ul>
<li>
<p><strong>text</strong> → a valid JSON string (enclosed in double quotes).</p>
</li>
</ul>
<hr>
<h3><strong>Example:</strong></h3>
<pre><code class="language-javascript">const json = '{"result": true, "count": 42}';
const obj = JSON.parse(json);

console.log(obj.count);  // Output: 42
console.log(obj.result); // Output: true
</code></pre>
<hr>
<h3><strong>QA Example – API Response Validation:</strong></h3>
<p>When you get a JSON response as a string from an API:</p>
<pre><code class="language-javascript">const response = '{"status": "Passed", "duration": 5}';
const data = JSON.parse(response);

if (data.status === "Passed") {
  console.log("Test Passed ✅");
} else {
  console.log("Test Failed ❌");
}
</code></pre>
<hr>
<h2><strong>2. JSON.stringify()</strong></h2>
<h3><strong>Purpose:</strong></h3>
<p><code inline="">JSON.stringify()</code> converts a JavaScript object <strong>back into a JSON string</strong>.<br>
Useful when sending data <strong>to a web server</strong> or saving test data in JSON format.</p>
<hr>
<h3><strong>Example:</strong></h3>
<pre><code class="language-javascript">const testData = {
  name: "Login Test",
  status: "Passed",
  duration: 10
};

const jsonString = JSON.stringify(testData);
console.log(jsonString);
// Output: {"name":"Login Test","status":"Passed","duration":10}
</code></pre>
<hr>
<h2><strong>QA Use Cases</strong></h2>

Scenario | JSON Method Used | Purpose
-- | -- | --
Validating API response data | JSON.parse() | Convert response to object for assertions
Sending test data to server | JSON.stringify() | Convert object to JSON format
Reading mock data from file | JSON.parse() | Convert string data to usable object
Logging results | JSON.stringify() | Store results in JSON format


<hr>
<h2><strong>💡 QA Tips</strong></h2>
<ul>
<li>
<p>Always ensure your JSON string is <strong>valid and properly formatted</strong> (double quotes <code inline="">" "</code>).</p>
</li>
<li>
<p><code inline="">JSON.parse()</code> will <strong>throw an error</strong> if the string is not valid JSON.</p>
</li>
<li>
<p>Use <code inline="">try...catch</code> to handle parsing errors safely:</p>
<pre><code class="language-javascript">try {
  const obj = JSON.parse('{"valid": true}');
  console.log(obj.valid);
} catch (error) {
  console.error("Invalid JSON data!");
}
</code></pre>
</li>
</ul>
<hr>

</body>
</html>