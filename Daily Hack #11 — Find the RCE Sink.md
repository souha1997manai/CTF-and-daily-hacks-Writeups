# Daily Hack #11 — Find the RCE Sink

![Category](https://img.shields.io/badge/Category-Web_%26_API_Security-0e8a8a)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-2ea44f)
![Date](https://img.shields.io/badge/Date-June_27%2C_2026-informational)

## 📌 Challenge Overview

<img width="1085" height="812" alt="image" src="https://github.com/user-attachments/assets/e2c45ed6-1581-4531-a83d-eb83b9180372" />


**Goal:** Identify the vulnerable Python built-in function (sink) that leads to Remote Code Execution (RCE).

---

## 🔍 Analysis

By inspecting `app.py`, we see a minimal Flask application exposing a single endpoint at `/api/calc`:

On line 8, user-controlled input is pulled directly from the expr query parameter without any validation, sanitization, or parsing.

On line 9, that raw string is passed directly into Python's built-in eval() function.

!!!!   Why It's Vulnerable (RCE)

eval() does not restrict input to mathematical expressions, it parses and executes any valid Python expression in the current context. An attacker can abuse this to import modules and execute arbitrary OS commands:

HTTP

GET /api/calc?expr=__import__('os').system('id') HTTP/1.1

Or to read the command output directly in the JSON response:

HTTP

GET /api/calc?expr=__import__('os').popen('whoami').read() HTTP/1.1

---

# Remediation

Never pass untrusted input to eval() (or exec()). To safely evaluate simple math expressions:

Use ast.literal_eval() if you only need to parse Python literals (strings, numbers, tuples, lists, dicts, booleans).

Use a dedicated safe expression parser (such as simpleeval, or a custom AST walker that strictly allowlists arithmetic nodes like ast.Add, ast.Sub, ast.Mult, ast.Div).

## Notes 

Source-to-Sink Tracing: Always trace user-controlled inputs (like Flask's request.args.get('expr')) from the source straight into dangerous execution functions (sinks).

The Danger of eval(): Python's eval() doesn't just do math, it evaluates any valid Python expression. Passing untrusted input to it turns a simple calculator feature into full Remote Code Execution (RCE) (e.g., via __import__('os').popen(...)).

Intent vs. Reality: Even though the developer's comment says it's a "quick math helper", code doesn't enforce developer intent. Without strict parsing, users control the execution context.

Never use eval() (or exec()) on untrusted input. Instead, use ast.literal_eval() for literals, or a dedicated safe math/expression parser (like simpleeval or an allowlisted AST walker) for arithmetic.
