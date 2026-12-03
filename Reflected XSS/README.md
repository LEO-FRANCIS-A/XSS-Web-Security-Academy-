<div align="center">

# 🌐 Reflected Cross-Site Scripting (Reflected XSS)

### Understanding Injection Contexts, Input Filtering & Exploitation Techniques

![Focus](https://img.shields.io/badge/Focus-Web%20Application%20Security-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-PortSwigger-orange?style=for-the-badge)
![Approach](https://img.shields.io/badge/Approach-Hands--On-brightgreen?style=for-the-badge)
![Labs](https://img.shields.io/badge/Labs-16%20Completed-success?style=for-the-badge)

**Understand the reflection. Identify the context. Explore the exploit.**

[📚 Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/reflected) • [🔬 Cross-Site Scripting](https://portswigger.net/web-security/cross-site-scripting) • [🛡️ Web Security Academy](https://portswigger.net/web-security)

</div>

---

## 👋 Welcome!

Welcome to the Reflected Cross-Site Scripting section of my Web Security Academy learning repository.

This section documents my practical exploration of Reflected XSS vulnerabilities through PortSwigger Web Security Academy.

The focus is on understanding how applications process user-controlled input, how that input gets reflected in HTTP responses, and how different HTML and JavaScript contexts can introduce opportunities for script execution.

Throughout these labs, I explore different injection contexts, input filtering mechanisms, character encoding, browser parsing behavior, and techniques for bypassing security restrictions.

Rather than simply collecting payloads, the objective is to understand why each payload works and how the browser interprets the injected content.

**Progress: 16 / 16 Labs Completed** 🟢

---

## 🧠 1. What Is Reflected XSS?

**Reflected Cross-Site Scripting (Reflected XSS)** is a web security vulnerability that occurs when an application receives user-controlled data through an HTTP request and includes that data in its immediate HTTP response without proper output encoding.

In simple terms, an application takes input from a user and displays it back on the webpage without safely handling it. If the input contains malicious JavaScript, the browser may interpret and execute it.

Unlike Stored XSS, the malicious input is not permanently saved by the application. It is reflected directly in the response to the request.

---

## ⚙️ 2. How Does Reflected XSS Work?

Consider a website that provides a search functionality.

A user searches for the word:

```text
gift
```

The application receives the search term through a URL parameter:

```http
https://example.com/search?term=gift
```

The server processes the request and returns a response containing the search term:

```html
<p>You searched for: gift</p>
```

This is normal behavior.

However, suppose the application does not properly encode the supplied input.

An attacker can construct a URL containing JavaScript instead of a normal search term:

```text
https://example.com/search?term=<script>alert(1)</script>
```

The server reflects this input in its response:

```html
<p>You searched for: <script>alert(1)</script></p>
```

When a victim visits this URL, their browser interprets the injected script as part of the webpage and executes it.

This demonstrates a successful Reflected XSS attack.

---

## 🔄 3. Understanding the Attack Flow

The attack follows this sequence:

1. An attacker identifies a vulnerable input field or URL parameter.
2. The attacker crafts a malicious input containing JavaScript.
3. The malicious input is sent to the server through an HTTP request.
4. The server includes the input in its immediate HTTP response without proper encoding.
5. The victim's browser receives and processes the response.
6. The injected JavaScript executes in the context of the vulnerable website.

### Attack Flow

```text
Attacker
   |
   | Crafts malicious URL
   v
Victim visits the URL
   |
   | HTTP Request
   v
Vulnerable Web Server
   |
   | Reflects untrusted input
   v
HTTP Response
   |
   | Contains injected JavaScript
   v
Victim's Browser
   |
   v
JavaScript Execution
```

---

## 🔍 4. Common Injection Points

Reflected XSS can occur in different parts of a web application, including:

- Search functionality.
- URL query parameters.
- Login and error messages.
- Form submissions.
- HTTP request parameters reflected in responses.
- User-controlled values displayed in application messages.

The vulnerability depends on how the application processes and renders the supplied input, not simply where the input originates.

---

## 🧪 5. Practical Labs

Theory becomes more meaningful when you can reproduce vulnerabilities yourself.

This section contains my completed Reflected XSS experiments from PortSwigger Web Security Academy.

The 16 labs explore different injection contexts, filtering mechanisms, JavaScript execution environments, and CSP-related restrictions.

Each lab has its own directory containing the corresponding practical writeup and supporting documentation.

### Lab Progress

| # | Lab | Status | Documentation |
|---|---|---|---|
| 01 | Reflected XSS into HTML Context with Nothing Encoded | 🟢 Solved | [View Lab 01](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2001) |
| 02 | Reflected XSS into HTML Context with Most Tags and Attributes Blocked | 🟢 Solved | [View Lab 02](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2002) |
| 03 | Reflected XSS into HTML Context with All Tags Blocked Except Custom Ones | 🟢 Solved | [View Lab 03](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2003) |
| 04 | Reflected XSS with Event Handlers and `href` Attributes Blocked | 🟢 Solved | [View Lab 04](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2004) |
| 05 | Reflected XSS with Some SVG Markup Allowed | 🟢 Solved | [View Lab 05](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2005) |
| 06 | Reflected XSS into Attribute with Angle Brackets HTML-Encoded | 🟢 Solved | [View Lab 06](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2006) |
| 07 | Reflected XSS in Canonical Link Tag | 🟢 Solved | [View Lab 07](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2007) |
| 08 | Reflected XSS into a JavaScript String with Single Quote and Backslash Escaped | 🟢 Solved | [View Lab 08](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2008) |
| 09 | Reflected XSS into a JavaScript String with Angle Brackets HTML-Encoded | 🟢 Solved | [View Lab 09](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2009) |
| 10 | Reflected XSS into a JavaScript String with Angle Brackets and Double Quotes HTML-Encoded and Single Quotes Escaped | 🟢 Solved | [View Lab 10](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2010) |
| 11 | Reflected XSS in a JavaScript URL with Some Characters Blocked | 🟢 Solved | [View Lab 11](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2011) |
| 12 | Reflected XSS into a Template Literal with Angle Brackets, Single, Double Quotes, Backslash and Backticks Unicode-Escaped | 🟢 Solved | [View Lab 12](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2012) |
| 13 | Reflected XSS with AngularJS Sandbox Escape Without Strings | 🟢 Solved | [View Lab 13](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2013) |
| 14 | Reflected XSS with AngularJS Sandbox Escape and CSP | 🟢 Solved | [View Lab 14](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2014) |
| 15 | Reflected XSS Protected by Very Strict CSP, with Dangling Markup Attack | 🟢 Solved | [View Lab 15](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2015) |
| 16 | Reflected XSS Protected by CSP, with CSP Bypass | 🟢 Solved | [View Lab 16](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2016) |

### Concepts Explored Through These Labs

The completed exercises cover several important Reflected XSS concepts.

<details>
<summary>🔹 HTML Context Injection</summary>

- Reflected XSS into HTML context.
- HTML tag and attribute filtering.
- Custom HTML elements.
- SVG-based injection.
- HTML attribute injection.
- Canonical link tag injection.

</details>

<details>
<summary>🔹 JavaScript Context Injection</summary>

- JavaScript string injection.
- Single-quote and backslash escaping.
- HTML encoding inside JavaScript contexts.
- Template literal injection.
- JavaScript URL injection.

</details>

<details>
<summary>🔹 Framework-Based Injection</summary>

- AngularJS expression injection.
- AngularJS sandbox escape.
- Sandbox escape without strings.

</details>

<details>
<summary>🔹 Security Restrictions and Bypasses</summary>

- HTML tag and attribute restrictions.
- Character filtering.
- Content Security Policy (CSP).
- AngularJS sandbox restrictions.
- Dangling markup attacks.
- CSP bypass techniques.

</details>

---

## ⚠️ 6. Why Is Reflected XSS Dangerous?

Successful exploitation can allow an attacker to execute JavaScript in another user's browser under the vulnerable website's origin.

Depending on the application's functionality and security controls, this may allow an attacker to:

- Perform actions on behalf of the victim.
- Access sensitive information available to JavaScript.
- Modify webpage content.
- Capture information entered into vulnerable pages.
- Redirect users to malicious websites.
- Abuse authenticated sessions where applicable.

The actual impact depends on the application's security configuration, browser protections, and the victim's privileges.

---

## 🔀 7. Reflected XSS vs Stored XSS vs DOM-Based XSS

| Feature | Reflected XSS | Stored XSS | DOM-Based XSS |
|---|---|---|---|
| Input handling | Reflected in an immediate server response | Stored and retrieved later | Processed by client-side JavaScript |
| Storage | Not permanently stored | Stored on the server or another persistent location | Not required |
| Execution | When the victim receives the crafted response | When the stored content is rendered | When vulnerable client-side code processes the input |
| Typical example | Search parameter | Blog comment | URL fragment passed to an unsafe DOM sink |

---

## 🛡️ 8. Prevention and Mitigation

Developers can prevent Reflected XSS by following these practices.

### 1. Context-Aware Output Encoding

Encode untrusted data according to the context in which it is inserted.

For example, data inserted into HTML text should be HTML-encoded so that special characters are treated as text rather than markup.

### 2. Use Secure Templating Engines

Use templating systems that automatically perform contextual output encoding.

Avoid directly concatenating untrusted input into HTML.

### 3. Validate Input

Validate incoming data based on the expected format and purpose.

Input validation is useful, but it should not replace proper output encoding.

### 4. Implement Content Security Policy (CSP)

A properly configured Content Security Policy can restrict which scripts a browser is allowed to execute.

CSP provides an additional layer of protection but should not replace secure output handling.

### 5. Avoid Unsafe DOM Operations

When working with client-side JavaScript, prefer safe APIs such as `textContent` instead of inserting untrusted data through `innerHTML`.

---

## 🛠️ 9. Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Burp Suite | Intercepting, inspecting, and modifying HTTP requests and responses. |
| Burp Proxy | Monitoring application requests and responses. |
| Burp Repeater | Testing requests and payload variations. |
| Burp Intruder | Automating payload and input testing. |
| Browser Developer Tools | Inspecting HTML, JavaScript, and browser behavior. |
| JavaScript | Understanding script execution and JavaScript injection contexts. |
| HTML | Analyzing HTML elements, attributes, and injection contexts. |
| PortSwigger Web Security Academy | Practicing Reflected XSS vulnerabilities in controlled lab environments. |

---

## 🎯 10. Key Takeaways

1. Reflected XSS occurs when user-controlled input is included in an immediate HTTP response without proper handling.
2. URL parameters and form inputs are common sources of attacker-controlled data.
3. The browser may interpret injected HTML and JavaScript as part of the webpage.
4. Unlike Stored XSS, the malicious input does not need to be persistently stored.
5. Different injection contexts require different approaches to understanding and testing the vulnerability.
6. Input filtering and character encoding can affect how injected content is interpreted.
7. Context-aware output encoding is one of the primary defenses against Reflected XSS.

---

## 📚 11. References

- [PortSwigger — What Is Reflected Cross-Site Scripting?](https://portswigger.net/web-security/cross-site-scripting/reflected)
- [PortSwigger — Cross-Site Scripting](https://portswigger.net/web-security/cross-site-scripting)
- [OWASP — Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [MDN — Cross-Site Scripting (XSS)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS)

---

<div align="center">

## 💻 Learn. Experiment. Understand. Secure.

**16 Reflected XSS Labs Completed**

Thanks for exploring this section of my cybersecurity learning journey!

![Cybersecurity](https://img.shields.io/badge/Made%20For-Cybersecurity%20Learning-blue?style=flat-square)
![Web Security](https://img.shields.io/badge/Domain-Web%20Application%20Security-green?style=flat-square)

</div>

---

### ⚠️ Disclaimer

This documentation is intended for educational purposes and cybersecurity learning.

All practical exploitation activities are performed within PortSwigger Web Security Academy's intentionally vulnerable lab environments.

Never test these techniques against systems without explicit authorization.
