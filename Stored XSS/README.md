<div align="center">

# 🌐 Stored Cross-Site Scripting (Stored XSS)

### Understanding Persistent Injection, Unsafe User Input & Exploitation Techniques

![Focus](https://img.shields.io/badge/Focus-Web%20Application%20Security-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-PortSwigger-orange?style=for-the-badge)
![Approach](https://img.shields.io/badge/Approach-Hands--On-brightgreen?style=for-the-badge)
![Labs](https://img.shields.io/badge/Labs-6%20Completed-success?style=for-the-badge)

**Understand the injection. Explore persistence. Analyze the impact.**

[📚 Stored XSS](https://portswigger.net/web-security/cross-site-scripting/stored) • [🔬 Cross-Site Scripting](https://portswigger.net/web-security/cross-site-scripting) • [🛡️ Web Security Academy](https://portswigger.net/web-security)

</div>

---

## 👋 Welcome!

Welcome to the Stored Cross-Site Scripting section of my Web Security Academy learning repository.

This section documents my practical exploration of Stored XSS vulnerabilities through PortSwigger Web Security Academy.

The focus is on understanding how applications store user-controlled input, how that content is retrieved and rendered for other users, and how improper output encoding or sanitization can lead to JavaScript execution.

Throughout these labs, I explore different injection contexts, HTML attribute handling, event handlers, and exploitation techniques involving sensitive information and application security mechanisms.

Rather than simply collecting payloads, the objective is to understand why each payload works, how stored content reaches another user's browser, and what makes the vulnerability exploitable.

**Progress: 6 / 6 Labs Completed** 🟢

---

## 🧠 1. What Is Stored XSS?

**Stored Cross-Site Scripting (Stored XSS)** is a web security vulnerability that occurs when an application stores user-controlled input and later displays it to other users without proper output encoding or sanitization.

In simple terms, an attacker submits malicious content to a website, and the application saves it. Whenever another user visits the affected page, the application displays that content, potentially causing the attacker's JavaScript to execute in the visitor's browser.

Unlike Reflected XSS, the malicious input does not need to be submitted again through a specially crafted URL every time someone visits the affected page. It is already stored by the application.

Stored XSS is also commonly called **Persistent XSS** because the malicious content remains available until it is removed or modified.

---

## ⚙️ 2. How Does Stored XSS Work?

Consider a blog website that allows users to post comments.

A normal user submits the following comment:

```text
This is a useful article!
```

The application stores the comment in its database.

Whenever someone visits the blog post, the application retrieves the comment and displays it:

```html
<p>This is a useful article!</p>
```

This is expected behavior.

However, suppose the application does not properly encode or sanitize user-submitted content.

An attacker submits the following instead:

```html
<script>alert(1)</script>
```

The application stores this content without safely handling it.

When another user visits the blog post, the application retrieves the stored content and includes it in the webpage:

```html
<p><script>alert(1)</script></p>
```

The browser interprets the script element as executable JavaScript.

As a result, the JavaScript executes whenever the affected content is rendered in a context where the browser processes the script.

This demonstrates a successful Stored XSS attack.

---

## 🔄 3. Understanding the Attack Flow

The attack follows this sequence:

1. An attacker identifies a functionality that accepts and stores user input.
2. The attacker submits malicious content containing JavaScript.
3. The application stores the submitted content.
4. Another user visits the affected webpage.
5. The application retrieves the stored content.
6. The content is included in the webpage without proper output encoding or sanitization.
7. The victim's browser interprets and executes the injected JavaScript.

### Attack Flow

```text
Attacker
   |
   | Submits malicious input
   v
Vulnerable Web Application
   |
   | Stores the input
   v
Database
   |
   | Retrieves stored content
   v
Web Application
   |
   | Generates HTML Response
   v
Victim's Browser
   |
   v
JavaScript Execution
```

---

## 🔍 4. Common Injection Points

Stored XSS can occur in any functionality that accepts and stores user-controlled content, including:

- Blog comments.
- User profile information.
- Display names and usernames.
- Product reviews.
- Forum posts.
- Support tickets.
- Chat messages.
- Uploaded content and metadata.

Any stored user input that is later rendered unsafely can potentially introduce a Stored XSS vulnerability.

---

## 🧪 5. Practical Labs

Theory becomes more meaningful when you can reproduce vulnerabilities yourself.

This section contains my completed Stored XSS experiments from PortSwigger Web Security Academy.

The six labs explore different HTML contexts, attribute handling, event handlers, and practical exploitation scenarios involving sensitive information and CSRF defenses.

Each lab has its own directory containing the corresponding practical writeup, payloads, technical observations, and exploitation methodology.

### Lab Progress

| # | Lab | Status | Documentation |
|---|---|---|---|
| 01 | Stored XSS into HTML Context with Nothing Encoded | 🟢 Solved | [View Lab 01](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Stored%20XSS/Lab%20-%2001) |
| 02 | Stored XSS into Anchor `href` Attribute with Double Quotes HTML-Encoded | 🟢 Solved | [View Lab 02](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Stored%20XSS/Lab%20-%2002) |
| 03 | Stored XSS into onclick Event Handler with Angle Brackets and Double Quotes HTML-Encoded and Single Quotes and Backslash Escaped | 🟢 Solved | [View Lab 03](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Stored%20XSS/Lab%20-%2003) |
| 04 | Exploiting Cross-Site Scripting to Steal Cookies | 🟢 Solved | [View Lab 04](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Stored%20XSS/Lab%20-%2004) |
| 05 | Exploiting Cross-Site Scripting to Capture Passwords | 🟢 Solved | [View Lab 05](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Stored%20XSS/Lab%20-%2005) |
| 06 | Exploiting XSS to Bypass CSRF Defenses | 🟢 Solved | [View Lab 06](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Stored%20XSS/Lab%20-%2006) |

### Concepts Explored Through These Labs

The completed exercises cover several important Stored XSS concepts.

<details>
<summary>🔹 HTML and Attribute Injection</summary>

- Stored XSS into HTML context.
- HTML attribute injection.
- Anchor `href` attribute injection.
- HTML encoding.
- JavaScript event-handler injection.
- Single-quote and backslash escaping.

</details>

<details>
<summary>🔹 Persistent XSS Exploitation</summary>

- Stored malicious input.
- Persistent script execution.
- Exploitation through user-generated content.
- Impact on users visiting affected pages.

</details>

<details>
<summary>🔹 Sensitive Information Capture</summary>

- Cookie theft.
- Password capture.
- Access to information available through browser-side JavaScript.

</details>

<details>
<summary>🔹 XSS and CSRF</summary>

- Exploiting XSS to bypass CSRF defenses.
- Understanding the relationship between XSS and CSRF protection.
- Using an XSS vulnerability to interact with application security mechanisms.

</details>

---

## ⚠️ 6. Why Is Stored XSS Dangerous?

Stored XSS can be particularly dangerous because the malicious content remains in the application and may affect multiple users.

An attacker does not necessarily need to convince every victim to click a specially crafted URL. Users may trigger the vulnerability simply by visiting a page containing the stored payload.

Depending on the application's functionality and security controls, successful exploitation may allow an attacker to:

- Perform actions on behalf of authenticated users.
- Access sensitive information available to JavaScript.
- Modify webpage content.
- Capture information entered into vulnerable pages.
- Redirect users to malicious websites.
- Abuse authenticated sessions where applicable.

The impact depends on the application's security configuration, browser protections, and the privileges of affected users.

---

## 🔀 7. Stored XSS vs Reflected XSS vs DOM-Based XSS

| Feature | Stored XSS | Reflected XSS | DOM-Based XSS |
|---|---|---|---|
| Input handling | Stored and retrieved later | Reflected in an immediate server response | Processed by client-side JavaScript |
| Storage | Stored persistently | Not permanently stored | Not required |
| Execution | When stored content is rendered | When the victim receives the crafted response | When vulnerable client-side code processes the input |
| Typical example | Blog comment | Search parameter | URL fragment passed to an unsafe DOM sink |

**Important:** Stored and Reflected XSS describe how the malicious input is delivered and handled. DOM-based XSS describes a client-side execution mechanism. These categories can overlap; for example, stored data can also reach an unsafe DOM sink.

---

## 🛡️ 8. Prevention and Mitigation

Developers can prevent Stored XSS by following these practices.

### 1. Context-Aware Output Encoding

Always encode untrusted data before rendering it in HTML.

For example, if a user submits:

```html
<script>alert(1)</script>
```

The application should display it as text rather than allowing the browser to interpret it as an HTML script element.

### 2. Use Safe DOM APIs

When displaying user-generated content as plain text, use `textContent` instead of `innerHTML`.

Example:

```javascript
element.textContent = userInput;
```

This treats the supplied value as text rather than parsing it as HTML.

### 3. Use Trusted HTML Sanitization Libraries

If an application needs to support user-supplied HTML, use a reputable HTML sanitization library.

The sanitizer should be configured to allow only the HTML elements and attributes required by the application.

### 4. Treat Stored Data as Untrusted

Storing user input in a database does not make it safe.

Data must still be handled securely whenever it is retrieved and displayed.

### 5. Implement Content Security Policy (CSP)

A properly configured Content Security Policy can restrict script execution and reduce the impact of successful XSS attacks.

However, CSP should be treated as an additional security layer rather than the primary defense.

---

## 🛠️ 9. Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Burp Suite | Intercepting, inspecting, and modifying HTTP requests and responses. |
| Burp Proxy | Monitoring communication between the browser and application. |
| Burp Repeater | Manually testing requests and payload variations. |
| Browser Developer Tools | Inspecting HTML, JavaScript, and browser behavior. |
| JavaScript | Understanding client-side execution and event handlers. |
| HTML | Analyzing injection contexts and browser parsing behavior. |
| PortSwigger Web Security Academy | Practicing Stored XSS vulnerabilities in controlled lab environments. |

---

## 🎯 10. Key Takeaways

1. Stored XSS occurs when malicious user input is saved and later rendered without proper handling.
2. Blog comments, profile details, reviews, and forum posts are common injection points.
3. The malicious payload can affect multiple users who visit the affected page.
4. Unlike Reflected XSS, the attacker does not need to resend the malicious input with every request.
5. Stored data must always be treated as untrusted.
6. Context-aware output encoding and safe DOM APIs are essential defenses against XSS.

---

## 📚 11. References

- [PortSwigger — What Is Stored Cross-Site Scripting?](https://portswigger.net/web-security/cross-site-scripting/stored)
- [PortSwigger — Cross-Site Scripting](https://portswigger.net/web-security/cross-site-scripting)
- [OWASP — Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [MDN — Cross-Site Scripting (XSS)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS)

---

<div align="center">

## 💻 Learn. Experiment. Understand. Secure.

**6 Stored XSS Labs Completed**

Thanks for exploring this section of my cybersecurity learning journey!

![Cybersecurity](https://img.shields.io/badge/Made%20For-Cybersecurity%20Learning-blue?style=flat-square)
![Web Security](https://img.shields.io/badge/Domain-Web%20Application%20Security-green?style=flat-square)

</div>

---

### ⚠️ Disclaimer

This documentation is intended for educational purposes and cybersecurity learning.

All practical exploitation activities are performed within PortSwigger Web Security Academy's intentionally vulnerable lab environments.

Never test these techniques against systems without explicit authorization.
