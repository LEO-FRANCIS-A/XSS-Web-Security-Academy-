<div align="center">

# 🌐 Cross-Site Scripting (XSS)

### Web Security Academy — Hands-On Learning & Practical Research

![Focus](https://img.shields.io/badge/Focus-Web%20Application%20Security-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-PortSwigger-orange?style=for-the-badge)
![Approach](https://img.shields.io/badge/Approach-Hands--On-brightgreen?style=for-the-badge)
![Labs](https://img.shields.io/badge/Labs-30%20Completed-success?style=for-the-badge)

**Understand the vulnerability. Explore the attack. Learn the defense.**

A practical cybersecurity repository documenting my journey through Cross-Site Scripting vulnerabilities using PortSwigger Web Security Academy.

[📚 Web Security Academy](https://portswigger.net/web-security) • [🔬 XSS Learning Path](https://portswigger.net/web-security/cross-site-scripting)

</div>

---

## 👋 Welcome!

Cross-Site Scripting (XSS) is one of the most important vulnerabilities in web application security.

It occurs when an application handles untrusted input in a way that allows an attacker to execute malicious JavaScript in another user's browser.

This repository documents my hands-on learning journey through XSS vulnerabilities, focusing on understanding how they work, identifying vulnerable injection points, analyzing browser behavior, and exploring different exploitation techniques.

Rather than simply collecting payloads, my goal is to understand the technical reasoning behind each vulnerability.

The repository currently contains **30 completed PortSwigger Web Security Academy labs**, organized into three major categories.

---

## 🧠 What Is Cross-Site Scripting?

Cross-Site Scripting is a client-side code injection vulnerability that allows attackers to execute malicious scripts in the context of a trusted website.

Depending on how the application processes and delivers untrusted input, XSS vulnerabilities can occur in different ways.

The three categories documented in this repository are:

| Category | Description |
|---|---|
| **DOM-Based XSS** | Occurs when client-side JavaScript processes attacker-controlled data and passes it to an unsafe source or sink, resulting in script execution. |
| **Reflected XSS** | Occurs when an application includes user-controlled input in an HTTP response and the browser interprets it as executable content. |
| **Stored XSS** | Occurs when malicious input is stored by an application and later delivered to users in a way that allows script execution. |

---

## 🗂️ Explore the Repository

The repository is organized into three main directories. Each directory contains its own README with an introduction to the vulnerability category and a collection of practical lab writeups.

### 01. DOM-Based XSS

**8 Labs Completed**

DOM-Based XSS occurs when client-side JavaScript handles attacker-controlled data in an unsafe way.

This section explores different DOM sources and sinks, JavaScript execution contexts, unsafe DOM manipulation, and exploitation techniques involving browser-side code.

**Topics explored:**
- DOM sources and sinks.
- `document.write()` and `innerHTML`.
- JavaScript URL handling.
- jQuery-based DOM manipulation.
- AngularJS expression injection.
- Reflected and stored DOM-based XSS.

[![Explore DOM XSS](https://img.shields.io/badge/EXPLORE-DOM%20XSS-blue?style=for-the-badge)](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/DOM%20XSS)

---

### 02. Reflected XSS

**16 Labs Completed**

Reflected XSS occurs when user-controlled input is immediately reflected in an application's response and interpreted by the browser.

This section explores different injection contexts, input filtering mechanisms, browser parsing behavior, and techniques for bypassing security restrictions.

**Topics explored:**
- HTML and HTML attribute contexts.
- JavaScript string injection.
- DOM-related reflection.
- SVG-based injection.
- AngularJS sandbox escape.
- Content Security Policy (CSP).
- CSP bypass techniques.
- HTML encoding and character filtering.

[![Explore Reflected XSS](https://img.shields.io/badge/EXPLORE-REFLECTED%20XSS-orange?style=for-the-badge)](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS)

---

### 03. Stored XSS

**6 Labs Completed**

Stored XSS occurs when an application stores attacker-controlled input and later displays it to other users without appropriate handling.

This section explores persistent injection points, unsafe HTML attributes, event handlers, and attacks involving the theft of sensitive information.

**Topics explored:**
- Stored HTML injection.
- HTML attribute injection.
- JavaScript event-handler injection.
- Cookie theft.
- Password capture.
- CSRF-related exploitation.

[![Explore Stored XSS](https://img.shields.io/badge/EXPLORE-STORED%20XSS-green?style=for-the-badge)](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Stored%20XSS)

---

### 04. XSS Prevention & Defense

**Defensive Security Guide**

Understanding how XSS vulnerabilities are exploited is only one part of web application security. Preventing these vulnerabilities is equally important.

This section focuses on defensive techniques, secure coding practices, and security mechanisms used to prevent and mitigate Cross-Site Scripting vulnerabilities.

**Topics explored:**
- Output encoding and context-aware escaping.
- Input validation and whitelisting.
- Safe HTML handling and sanitization.
- Template engine escaping.
- XSS prevention in PHP.
- Client-side JavaScript encoding.
- jQuery security considerations.
- Content Security Policy (CSP).
- Security testing using Burp Suite.

[![Explore XSS Prevention](https://img.shields.io/badge/EXPLORE-XSS%20PREVENTION-red?style=for-the-badge)](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Preventing%20XSS)

---

## 📊 Learning Progress

A snapshot of my completed practical work:

| Vulnerability Category | Completed Labs | Status |
|---|---:|---|
| DOM-Based XSS | 8 | 🟢 Completed |
| Reflected XSS | 16 | 🟢 Completed |
| Stored XSS | 6 | 🟢 Completed |
| **Total** | **30** | **🟢 Completed** |

**Progress: 30 / 30 Labs Completed**

---

## 🔬 My Learning Approach

Every lab is an opportunity to understand the vulnerability beyond the final payload.

My documentation focuses on the technical investigation and reasoning behind each exploitation technique.

The general workflow includes:

1. **Understand** — Identify the vulnerability and understand the lab objective.
2. **Investigate** — Inspect HTTP requests, responses, application behavior, and source code.
3. **Identify** — Locate injection points, sources, sinks, and execution contexts.
4. **Analyze** — Understand how the browser processes the supplied input.
5. **Exploit** — Develop and test an appropriate payload in the authorized lab environment.
6. **Understand** — Break down why the payload works and what makes the vulnerability possible.
7. **Defend** — Explore the root cause and recommended mitigation strategies.

Each individual lab writeup documents the relevant investigation, exploitation methodology, payloads, observations, and security lessons learned.

---

## 📝 Documentation & Handwritten Notes

Alongside the digital lab writeups, I have also started maintaining handwritten notes to strengthen my understanding of the concepts and exploitation techniques.

Currently, I have handwritten notes for more than 10 Cross-Site Scripting labs.

I plan to continue expanding these notes as I progress through additional vulnerability categories and labs.

The repository will serve as a collection of both practical experimentation and personal learning documentation.

---

## 📝 Handwritten Notes

Alongside the digital lab documentation, this repository also includes my handwritten PDF notes, documenting my understanding, explanations, and practical observations from solving the labs.

### Reflected XSS

- [Lab 07 – Reflected XSS in canonical link tag](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2007)
- [Lab 08 – Reflected XSS into a JavaScript String with Single Quote and Backslash Escaped](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2008)
- [Lab 09 – Reflected XSS into a JavaScript String with Angle Brackets HTML-Encoded](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2009)
- [Lab 10 – Reflected XSS into a JavaScript String with Angle Brackets and Double Quotes HTML-Encoded and Single Quotes Escaped](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2010)
- [Lab 11 – Reflected XSS in a JavaScript URL with Some Characters Blocked](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2011)
- [Lab 12 – Reflected XSS into a Template Literal with Angle Brackets, Single, Double Quotes, Backslash and Backticks Unicode-Escaped](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2012)
- [Lab 13 – Reflected XSS with AngularJS Sandbox Escape Without Strings](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2013)
- [Lab 14 – Reflected XSS with AngularJS Sandbox Escape and CSP](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2014)
- [Lab 15 – Reflected XSS Protected by Very Strict CSP, with Dangling Markup Attack](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2015)
- [Lab 16 – Reflected XSS Protected by CSP, with CSP Bypass](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Reflected%20XSS/Lab%20-%2016)

### Stored XSS

- [Lab 03 – Stored XSS into onclick Event Handler with Angle Brackets and Double Quotes HTML-Encoded and Single Quotes and Backslash Escaped](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Stored%20XSS/Lab%20-%2003)
- [Lab 04 – Exploiting Cross-Site Scripting to Steal Cookies](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Stored%20XSS/Lab%20-%2004)
- [Lab 05 – Exploiting Cross-Site Scripting to Capture Passwords](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Stored%20XSS/Lab%20-%2005)
- [Lab 06 – Exploiting XSS to Bypass CSRF Defenses](https://github.com/LEO-FRANCIS-A/XSS-Web-Security-Academy-/tree/main/Stored%20XSS/Lab%20-%2006)

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Burp Suite | Intercepting, inspecting, and modifying HTTP requests and responses. |
| Burp Proxy | Monitoring communication between the browser and application. |
| Burp Repeater | Manually testing requests and payload variations. |
| Burp Intruder | Automating payload and input testing. |
| Browser Developer Tools | Inspecting the DOM, JavaScript, and browser behavior. |
| JavaScript | Understanding client-side execution and DOM manipulation. |
| HTML | Analyzing injection contexts and browser parsing behavior. |
| PortSwigger Web Security Academy | Practicing vulnerabilities in controlled lab environments. |

---

## 📚 Learning Resources

The primary learning platform used throughout this repository is PortSwigger Web Security Academy.

<div align="center">

### Cross-Site Scripting — Official Learning Resource

[![Start Learning](https://img.shields.io/badge/START%20LEARNING-PortSwigger%20Academy-orange?style=for-the-badge)](https://portswigger.net/web-security/cross-site-scripting)

[Explore the official XSS learning materials](https://portswigger.net/web-security/cross-site-scripting)

</div>

---

## 🚀 What's Next?

Completing these 30 labs has helped me build a stronger understanding of Cross-Site Scripting, browser behavior, injection contexts, and exploitation techniques.

The learning journey doesn't stop here.

I plan to continue exploring more web application security vulnerabilities, documenting practical experiments, and building a deeper understanding of offensive and defensive security.

---

<div align="center">

## 💻 Learn. Experiment. Understand. Secure.

**Thanks for visiting my repository!**

If you're exploring web application security or learning XSS, feel free to navigate through the three categories and explore the practical lab writeups.

![Cybersecurity](https://img.shields.io/badge/Made%20For-Cybersecurity%20Learning-blue?style=flat-square)
![Web Security](https://img.shields.io/badge/Domain-Web%20Application%20Security-green?style=flat-square)
![Labs](https://img.shields.io/badge/Practical%20Labs-30-success?style=flat-square)

</div>

---

### ⚠️ Disclaimer

This repository is maintained for educational and cybersecurity research purposes.

All practical exploitation activities are performed within PortSwigger Web Security Academy's intentionally vulnerable lab environments.

Never test these techniques against systems without explicit authorization.
