# Lab 14: Reflected XSS with AngularJS Sandbox Escape and CSP

![Difficulty](https://img.shields.io/badge/Difficulty-Expert-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Solved-brightgreen?style=for-the-badge)
![Vulnerability](https://img.shields.io/badge/Vulnerability-Reflected%20XSS-critical?style=for-the-badge)
![Technology](https://img.shields.io/badge/Technology-AngularJS%20%7C%20CSP-orange?style=for-the-badge)

---

## 1. Lab Overview

This lab demonstrates a Reflected Cross-Site Scripting (XSS) vulnerability involving **AngularJS expression evaluation**, an **AngularJS sandbox escape**, and a **Content Security Policy (CSP) bypass**.

The application uses AngularJS and implements CSP restrictions. These protections make conventional XSS techniques ineffective.

The objective was to perform an attack that:

1. Bypasses the restrictions imposed by CSP.
2. Escapes the AngularJS expression sandbox.
3. Executes JavaScript to display the victim's `document.cookie` using an alert dialog.

The main challenge was finding an execution path that did not depend on conventional inline JavaScript execution or the AngularJS `$eval` function.

## 2. Understanding the Application

Before constructing the exploit, I inspected the application's response and identified the AngularJS-related page structure.

The lab uses AngularJS through the following page configuration:

```html
<body ng-app ng-csp>
```

The important directive here is:

```html
ng-csp
```

It tells AngularJS to operate in CSP-compatible mode.

The page also contains a search functionality. The search term is reflected in the page's content, creating the injection point.

### Screenshot 1 — Lab Page and CSP Configuration

![Lab header showing AngularJS CSP configuration](screenshots/02-lab-header-csp.png)

The presence of `ng-csp` is important because it changes how AngularJS evaluates expressions. This means that techniques relying on conventional dynamic JavaScript execution may not work.

### Screenshot 2 — Reflected Search Functionality

![Reflected search functionality](screenshots/03-reflected-search-page.png)

The search functionality provides the reflected input that can be used to inject HTML into the AngularJS-controlled page.

## 3. Exploit Strategy

Instead of attempting to inject a conventional `<script>` element or use a native JavaScript event handler, I used AngularJS's own event-handling mechanism.

The approach combines several features:

| Component | Purpose |
|---|---|
| HTML injection | Introduces an input element into the page. |
| `ng-focus` | Triggers AngularJS expression evaluation when the element receives focus. |
| `$event` | Provides access to the browser event object. |
| `composedPath()` | Retrieves the event propagation path, which includes the `window` object. |
| `orderBy` | Evaluates an expression against elements in an array. |
| `(z=alert)(document.cookie)` | Assigns and invokes the alert function to execute the desired JavaScript. |
| `#x` | Targets the injected input element and triggers the focus event in this lab's execution flow. |

The important realization was that AngularJS directives can evaluate expressions even when conventional inline JavaScript execution is restricted by CSP.

## 4. Final Exploit Payload

The following payload was placed in the PortSwigger Exploit Server's response body.

Replace `YOUR-LAB-ID` with the actual lab identifier.

### Exploit Server Payload

```html
<script>
location='https://YOUR-LAB-ID.web-security-academy.net/?search=%3Cinput%20id=x%20ng-focus=$event.composedPath()|orderBy:%27(z=alert)(document.cookie)%27%3E#x';
</script>
```

### Screenshot 3 — Exploit Server Configuration

![Exploit Server payload](screenshots/01-exploit-server-payload.png)

### Execution Steps

1. Open the PortSwigger Exploit Server.
2. Paste the exploit into the response body.
3. Replace `YOUR-LAB-ID` with the actual lab identifier.
4. Click **Store**.
5. Click **Deliver exploit to victim**.
6. The victim is redirected to the crafted URL.
7. The injected input element is processed by the AngularJS application.
8. The fragment `#x` targets the injected element, triggering its focus event in the lab's execution flow.
9. AngularJS evaluates the injected expression.
10. The alert dialog displays the victim's `document.cookie`.

## 5. Understanding the Injected HTML

The URL contains an encoded HTML element. After URL decoding, the injected element is:

```html
<input id=x ng-focus=$event.composedPath()|orderBy:'(z=alert)(document.cookie)'>
```

This is the central part of the exploit.

It combines an HTML element, an AngularJS event directive, and an expression that uses browser event properties to reach a JavaScript execution context.

### A. `ng-focus` — AngularJS Event Directive

```html
ng-focus="..."
```

`ng-focus` is an AngularJS directive that evaluates an AngularJS expression when an element receives focus.

AngularJS provides several event directives, including:

- `ng-focus`
- `ng-click`
- `ng-blur`
- `ng-change`

These directives connect browser events to AngularJS expression evaluation.

In this lab, `ng-focus` acts as the execution trigger.

### B. `$event` — Accessing the Browser Event Object

```javascript
$event
```

AngularJS provides a special variable named `$event` inside event expressions.

It references the browser event object associated with the event that triggered the directive.

When the injected input receives focus, AngularJS makes the corresponding focus event available through `$event`.

This allows the expression to access properties and methods associated with the browser event.

### C. `composedPath()` — Accessing the Event Propagation Path

```javascript
$event.composedPath()
```

When a browser event occurs, it propagates through a sequence of DOM elements and browser objects.

The `composedPath()` method returns an array representing the event's propagation path.

Conceptually, the path can contain:

```text
input
  ↓
parent element
  ↓
body
  ↓
html
  ↓
document
  ↓
window
```

The important detail is that the returned array contains references to browser objects, including the `window` object.

This becomes useful because AngularJS's historical expression sandbox attempts to restrict direct access to sensitive objects such as `window`.

By obtaining the event propagation path, the expression can access an array containing the `window` reference without explicitly writing `window` in the expression.

**Note:** `composedPath()` is a standard browser API. The older `event.path` property is non-standard and associated with Chrome.

### D. `id=x` and `#x` — Triggering the Focus Event

The injected input contains:

```html
<input id=x>
```

The crafted URL ends with:

```text
#x
```

The fragment identifier targets the element whose ID is `x`.

In this lab's execution flow:

1. The browser navigates to the crafted URL.
2. The fragment `#x` identifies the injected input.
3. The browser brings the target element into focus.
4. The `ng-focus` directive is triggered.
5. AngularJS evaluates the injected expression.

This connects the URL navigation to the AngularJS expression execution.

### E. The `|` Operator and `orderBy` Filter

The relevant expression is:

```javascript
$event.composedPath()|orderBy:'(z=alert)(document.cookie)'
```

In ordinary JavaScript, `|` is the bitwise OR operator.

However, in AngularJS expressions, the pipe symbol introduces a filter.

The general syntax is:

```javascript
expression | filterName:argument
```

In this payload:

- `$event.composedPath()` returns the event propagation path as an array.
- `orderBy` is the AngularJS filter.
- The expression inside the quotes is supplied as the filter argument.

The `orderBy` filter evaluates its supplied expression against elements in the array while processing them.

Since the event propagation path includes the `window` object, the filter's evaluation context can be used to resolve global functions such as `alert`.

This provides the evaluation mechanism required by the exploit.

### F. `(z=alert)(document.cookie)` — AngularJS Sandbox Escape

This is the most important part of the payload.

```javascript
(z=alert)(document.cookie)
```

Let's break it down.

**Step 1 — Assigning the function**

```javascript
z=alert
```

This assigns the `alert` function reference to a variable named `z`.

Conceptually:

```javascript
z = alert;
```

Now `z` references the same function as `alert`.

**Step 2 — Invoking the function**

```javascript
(z=alert)(document.cookie)
```

The expression assigns the function to `z` and immediately invokes the resulting function reference.

Conceptually, this is similar to:

```javascript
z = alert;
z(document.cookie);
```

The value of `document.cookie` is passed as the argument to the alert function.

**Why does this help bypass the sandbox?**

AngularJS historically attempted to detect and restrict dangerous operations, particularly calls involving sensitive global objects and functions.

Directly referencing and invoking global functions can trigger these protections.

The assignment-and-invocation technique changes how the function reference is accessed and invoked. Combined with the `orderBy` evaluation context and the event propagation path, it helps evade the historical sandbox's restrictions.

As a result, the browser executes:

```javascript
alert(document.cookie);
```

## 6. Understanding the CSP Bypass

Content Security Policy (CSP) is a browser security mechanism that controls which resources and execution mechanisms are permitted by a website.

Depending on the policy, CSP can restrict:

- Inline JavaScript.
- Scripts loaded from unauthorized sources.
- Dynamic code execution using mechanisms such as `eval()`.

AngularJS normally evaluates expressions using mechanisms that can involve the JavaScript `Function` constructor.

However, when AngularJS detects CSP mode, it uses a different expression-evaluation mechanism that avoids relying on the `Function` constructor.

This means that some conventional AngularJS sandbox escape techniques that depend on dynamic code generation will not work in CSP mode.

However, AngularJS still supports its own event directives.

For example:

```html
<input ng-focus="someExpression">
```

When the input receives focus, AngularJS evaluates the supplied expression.

This provides an alternative expression-evaluation mechanism that can be abused when an attacker can inject HTML into an AngularJS application.

In this lab, the exploit combines:

1. An injected HTML input element.
2. The AngularJS `ng-focus` directive.
3. The `$event` object.
4. The event propagation path containing `window`.
5. The `orderBy` filter.
6. Assignment-based function invocation.

Together, these techniques allow JavaScript execution despite the CSP restrictions and AngularJS sandbox protections.

## 7. Complete Attack Flow

The entire attack can be summarized as follows:

| Stage | Technique | Purpose |
|---|---|---|
| 1 | HTML injection | Inject an input element into the vulnerable application. |
| 2 | `id=x` | Give the injected element an identifiable target. |
| 3 | `#x` | Target the injected element and trigger focus. |
| 4 | `ng-focus` | Execute an AngularJS expression when focus occurs. |
| 5 | `$event` | Access the browser event object. |
| 6 | `composedPath()` | Retrieve the event propagation path containing `window`. |
| 7 | `orderBy` | Evaluate an expression against elements in the returned array. |
| 8 | `(z=alert)(document.cookie)` | Invoke the global alert function through the expression evaluation context. |
| 9 | `alert(document.cookie)` | Display the victim's cookie value. |

## 8. Important Concepts Learned

### Content Security Policy (CSP)

A browser security mechanism that restricts script sources and certain execution mechanisms to reduce the risk of XSS.

### AngularJS Expression Evaluation

AngularJS evaluates expressions inside templates and directives. If attacker-controlled input reaches an expression-evaluation context, it can result in client-side template injection.

### AngularJS Sandbox

A historical security mechanism intended to restrict dangerous operations within AngularJS expressions. It was not a complete security boundary, and sandbox escapes were discovered.

### AngularJS Event Directives

Directives such as `ng-focus` execute AngularJS expressions when browser events occur.

### Event Propagation

Browser events travel through a sequence of DOM elements and objects. The `composedPath()` method exposes this sequence.

### `orderBy` Filter

An AngularJS filter that sorts an array using an expression evaluated against its elements. In this lab, it provides the evaluation context used to reach the `window` object.

### Function Reference Assignment

Assigning `alert` to `z` and invoking it through `(z=alert)(document.cookie)` helps avoid the sandbox's direct global-function invocation checks.

## 9. Root Cause

The root cause is the combination of unsafe HTML injection and AngularJS expression evaluation.

The application allows attacker-controlled input to be reflected into an AngularJS-controlled page. The injected HTML introduces an AngularJS directive that evaluates an expression when the element receives focus.

Although CSP restricts conventional JavaScript execution mechanisms, AngularJS still evaluates expressions through its own directive system.

The historical AngularJS sandbox also fails to provide a reliable security boundary against this combination of browser features and expression-evaluation behavior.

## 10. Security Lessons and Mitigation

This lab demonstrates that CSP and framework-level expression restrictions should not be treated as substitutes for preventing injection.

Recommended mitigations:

1. **Prevent HTML injection:** Treat user-controlled input as untrusted and encode it appropriately before rendering.
2. **Avoid compiling untrusted templates:** Never allow attacker-controlled data to become AngularJS expressions or templates.
3. **Use safe DOM APIs:** Prefer APIs such as `textContent` when displaying untrusted text.
4. **Avoid unsafe AngularJS directives:** Do not allow untrusted input to introduce executable directives into AngularJS-managed content.
5. **Use a restrictive CSP:** Restrict script sources and avoid unsafe policies. CSP should be an additional security layer, not the primary XSS defense.
6. **Use maintained frameworks:** AngularJS is a legacy framework; applications should migrate to supported technologies and avoid relying on its historical sandbox.

## 11. Key Takeaway

This lab demonstrates how multiple individually legitimate browser and AngularJS features can be combined to produce a serious client-side security vulnerability.

The attack does not rely on a conventional `<script>` injection or a native inline JavaScript event handler.

Instead, it uses AngularJS's event system to trigger expression evaluation, retrieves the browser's event propagation path to obtain access to the `window` object, and abuses the `orderBy` filter to execute a global function while bypassing the historical AngularJS sandbox restrictions.

The central lesson is that **CSP, AngularJS expression evaluation, and the AngularJS sandbox are separate security mechanisms**. Understanding how they interact is essential when analyzing client-side template injection and CSP bypass vulnerabilities.
