<html><head></head><body><h1>Coding Standards</h1>
<p>These rules apply to all code in the Campus Complaint &amp; Maintenance System (Python, Django). Every team member follows them, and AI-generated code must follow them too.</p>
<h2>1. Style</h2>
<ul>
<li>Follow <strong>PEP 8</strong>. Check with <code>flake8</code> and format with <code>black</code>.</li>
</ul>
<h2>2. Documentation in code</h2>
<ul>
<li>Follow <strong>PEP 257</strong>: every module, class and function has a docstring.</li>
<li>The first line of a docstring is a short summary of what the code does.</li>
</ul>
<h2>3. Naming</h2>
<ul>
<li><code>snake_case</code> for functions and variables, <code>PascalCase</code> for classes, <code>UPPER_CASE</code> for constants.</li>
<li>Names must describe their purpose (for example <code>otp_expiry_minutes</code>, not <code>t</code>).</li>
</ul>
<h2>4. Clean code</h2>
<ul>
<li>No magic numbers. Use named constants, and every constant must be used.</li>
<li>No unused imports, variables or function parameters.</li>
<li>No duplicated code (DRY). Repeated logic goes into one function.</li>
</ul>
<h2>5. Architecture</h2>
<ul>
<li>We follow the MVC idea. Django implements it as MVT:</li>
</ul>

MVC | Django | File
-- | -- | --
Model | Model | models.py
Controller | View | views.py
View | Template | templates/*.html


<ul>
<li>CQRS and ECB are not used (too heavy for this project).</li>
</ul>
<h2>6. Code review</h2>
<ul>
<li>Run <strong>Pylint</strong> (with <code>pylint-django</code>) and <strong>flake8</strong> before opening a pull request.</li>
<li>Every pull request is reviewed by one teammate using this checklist: Design, Functionality, Complexity, Tests, Naming, Comments, Documentation.</li>
<li>Review comments are written as questions, for example: "I do not understand this name, can you explain?"</li>
<li>Results are recorded on the Code Review page.</li>
</ul>
<h2>7. Tests</h2>
<ul>
<li>Each Given-When-Then confirmation in the [[SRS Functional Requirements]] becomes at least one test.</li>
</ul>
<h2>8. Git</h2>
<ul>
<li>Code goes on its own branch, named <code>feature/F1-register</code>.</li>
<li>A pull request describes the change and ends with <code>Closes #n</code>.</li>
<li>No direct push to <code>main</code> for code.</li>
<li>Documentation is kept in this Wiki.</li>
</ul>
<h2>9. AI-assisted coding</h2>
<ul>
<li>Every prompt includes the standards on this page.</li>
<li>AI-generated code is checked with Pylint and flake8, then reviewed in a second chat and in the pull request.</li>
<li>Prompts, bugs found and fixes are logged on the AI Usage Log page.</li>
</ul></body></html>