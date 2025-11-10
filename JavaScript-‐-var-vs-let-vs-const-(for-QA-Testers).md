<html>
<body>
<h3>🧠 <strong>JavaScript: var vs let vs const (for QA Testers)</strong></h3>
<p><strong>Why it matters:</strong><br>
When writing automation scripts or testing web apps, knowing how variables behave helps avoid script errors.</p>
<hr>

Feature | var | let | const
-- | -- | -- | --
Scope | Visible everywhere in a function | Visible only inside { } block | Visible only inside { } block
Hoisting | Moves to top, becomes undefined | Moves to top but not usable before defined | Moves to top but not usable before defined
Change Value? | ✅ Yes | ✅ Yes | ❌ No
Re-declare? | ✅ Yes | ❌ No | ❌ No
Best Use | Avoid (old style) | When value changes | For fixed values


<hr>
<p><strong>🧩 Example:</strong></p>
<pre><code class="language-javascript">var a = 10;   // old way
let b = 20;   // can change later
const c = 30; // fixed, cannot change
</code></pre>
<hr>
<p><strong>💡 QA Tip:</strong><br>
When writing <strong>test scripts</strong>,</p>
<ul>
<li>
<p>Use <strong><code inline="">let</code></strong> for variables that may change (e.g., test data).</p>
</li>
<li>
<p>Use <strong><code inline="">const</code></strong> for constants (e.g., URLs, selectors).</p>
</li>
<li>
<p>Avoid <code inline="">var</code> — it can cause unexpected bugs due to hoisting.</p>
</li>
</ul>
<hr>

</body>
</html>