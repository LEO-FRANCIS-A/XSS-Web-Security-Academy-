# Lab 16: Reflected XSS Protected by CSP, with CSP Bypass

![Difficulty](https://img.shields.io/badge/Difficulty-Expert-red?style=flat-square)
![Status](https://img.shields.io/badge/Status-Solved-brightgreen?style=flat-square)
![Vulnerability](https://img.shields.io/badge/Vulnerability-Reflected%20XSS-red?style=flat-square)

---

## 1. Lab Objective

This lab contains a reflected Cross-Site Scripting (XSS) vulnerability protected by a Content Security Policy (CSP).

The objective is to perform an XSS attack that bypasses the existing CSP and successfully executes JavaScript by calling the `alert()` function.

The application reflects user-controlled search input into the page. However, the CSP prevents conventional XSS payloads from executing.

The challenge is to investigate the CSP configuration, identify a weakness in how the policy is constructed, and inject an additional CSP directive that allows inline JavaScript execution.

## 2. Initial Approach — Testing Reflected XSS

I started by interacting with the website's search functionality to determine whether user-controlled input was reflected in the response.

I entered the following payload into the search box:

```html
<img src=1 onerror=alert(1)>
```

The application reflected the supplied input into the page. However, the JavaScript did not execute.

This indicated that although a reflected XSS vulnerability existed, an additional security mechanism was preventing the browser from executing the injected JavaScript.

At this point, I needed to investigate the application's security headers to understand why the payload was blocked.

## 3. Investigating the Content Security Policy

I opened Burp Suite and inspected the HTTP response.

I discovered that the application returned a `Content-Security-Policy` header.

The important observation was that the policy contained a `report-uri` directive with a parameter named `token`.

Conceptually, the response header looked similar to:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; report-uri /csp-report?token=USER_INPUT
```

The important detail was that the `token` parameter was controllable through the URL.

This suggested that user-controlled input was being reflected into the actual CSP policy.

Instead of attempting to bypass the CSP through a conventional XSS payload, I could investigate whether the policy itself could be manipulated.

![CSP response header showing the report-uri directive and token parameter](./screenshots/01-csp-response-header-with-token-parameter.png)

## 4. Understanding CSP Policy Injection

A CSP policy consists of multiple directives separated by semicolons (`;`).

For example:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; report-uri /csp-report
```

Each directive controls a particular aspect of browser resource loading or execution.

The application reflected the user-controlled `token` parameter into the `report-uri` directive.

Because the parameter was controllable, I could attempt to inject a semicolon to terminate the existing directive and introduce another CSP directive.

The injected value was:

```text
;script-src-elem 'unsafe-inline'
```

The semicolon was particularly important because it separates CSP directives.

This technique is known as **CSP policy injection**.

## 5. Understanding `script-src` and `script-src-elem`

The original CSP contained a restrictive script policy:

```text
script-src 'self'
```

This prevents inline scripts from executing by default.

However, modern browsers support more specific CSP directives, including:

| Directive | Purpose |
|---|---|
| `script-src` | Controls script loading and execution when more specific script directives are absent. |
| `script-src-elem` | Controls script elements, including `<script>` tags. |
| `script-src-attr` | Controls inline event-handler attributes such as `onclick` and `onerror`. |

The important property of `script-src-elem` is that it takes precedence over `script-src` for script elements.

Therefore, injecting:

```text
script-src-elem 'unsafe-inline'
```

allows inline script elements even though the original policy contains:

```text
script-src 'self'
```

This does not automatically permit inline event handlers because those are controlled separately by `script-src-attr`, or by the applicable fallback directive.

For this lab, the goal was to execute an inline `<script>` element, so `script-src-elem` was the appropriate directive.

## 6. Initial Mistake — Injecting Everything Through the Search Box

My initial attempt was to enter the complete payload directly into the search box:

```text
<script>alert(1)</script>&token=;script-src-elem 'unsafe-inline'
```

However, this did not work.

The reason was how the browser constructs the URL when a value is submitted through a form.

Because I entered the entire string into the search field, the ampersand (`&`) was treated as part of the search value.

The browser encoded it as:

```text
%26
```

Conceptually, the resulting URL looked like:

```text
/?search=%3Cscript%3Ealert(1)%3C%2Fscript%3E%26token%3D...
```

This meant that `token` was not interpreted as a separate query parameter.

Instead, the entire string remained part of the `search` parameter.

This was the reason the CSP injection did not work.

### Important realization

The ampersand (`&`) is a query-string separator.

To control two separate parameters, I needed to construct the URL so that the ampersand remained an actual separator rather than becoming `%26` inside the search value.

## 7. Correct Approach — Separating the Search and Token Parameters

Instead of entering the complete payload into the search box, I manually constructed the URL.

The final URL followed this structure:

```text
https://YOUR-LAB-ID.web-security-academy.net/?search=<XSS_PAYLOAD>&token=<CSP_INJECTION>
```

The two parameters had separate responsibilities:

**Parameter 1 — `search`**

```html
<script>alert(1)</script>
```

This supplied the reflected XSS payload.

**Parameter 2 — `token`**

```text
;script-src-elem 'unsafe-inline'
```

This injected an additional directive into the CSP policy.

The ampersand separated the two parameters:

```text
&token=
```

This time, the application received the search payload and CSP injection as two independent values.

## 8. Final Exploit Payload

The final payload was:

```text
?search=<script>alert(1)</script>&token=;script-src-elem 'unsafe-inline'
```

URL-encoded form:

```text
https://YOUR-LAB-ID.web-security-academy.net/?search=%3Cscript%3Ealert(1)%3C%2Fscript%3E&token=;script-src-elem%20%27unsafe-inline%27
```

The payload performs two operations:

1. Injects an inline JavaScript script element through the reflected `search` parameter.
2. Injects `script-src-elem 'unsafe-inline'` into the CSP through the controllable `token` parameter.

The browser processes the modified CSP policy and allows the inline script element to execute.

The JavaScript payload is:

```javascript
alert(1);
```

This successfully bypasses the CSP restriction and satisfies the lab objective.

![Successful CSP bypass showing the alert(1) JavaScript execution](./screenshots/02-successful-csp-bypass-alert.png)

## 9. Complete Attack Flow

```text
             TARGET APPLICATION
                     |
                     v
           Enter XSS payload in search
                     |
                     v
           Payload reflected in page
                     |
                     v
           CSP prevents execution
                     |
                     v
           Inspect CSP in Burp Suite
                     |
                     v
        Discover controllable token parameter
                     |
                     v
           Attempt CSP policy injection
                     |
                     v
        Initial attempt fails because & is
        encoded as %26 inside search value
                     |
                     v
        Manually construct URL with separate
              search and token parameters
                     |
                     v
           Inject script-src-elem
              'unsafe-inline'
                     |
                     v
          CSP policy is manipulated
                     |
                     v
        Inline <script> becomes executable
                     |
                     v
                 alert(1)
                     |
                     v
                LAB SOLVED
```

## 10. Security Concepts Learned

### 1. Reflected Cross-Site Scripting

Reflected XSS occurs when an application includes user-controlled input in its response without appropriate output encoding or sanitization.

In this lab, the search parameter provided the reflected XSS injection point.

### 2. Content Security Policy

CSP is a browser-enforced security mechanism that restricts the sources and execution of resources such as JavaScript, stylesheets, images, and other content.

It provides an additional layer of protection against XSS.

### 3. CSP Policy Injection

CSP policy injection occurs when an attacker can manipulate user-controlled input that is incorporated into a CSP header.

By injecting semicolons and additional directives, an attacker may weaken the policy.

### 4. `script-src-elem`

The `script-src-elem` directive specifically controls script elements.

It takes precedence over `script-src` for `<script>` elements, allowing an injected directive to change the execution policy for those elements without replacing the original `script-src` directive.

### 5. `unsafe-inline`

The `'unsafe-inline'` source expression allows inline scripts in the contexts governed by the directive.

In this lab, it was used with `script-src-elem` to permit the injected inline script element.

### 6. URL Query Parameter Separation

The ampersand (`&`) separates query parameters.

When an ampersand is URL-encoded as `%26`, it becomes part of a parameter's value rather than separating two parameters.

Understanding this distinction was essential to getting the exploit working.

## 11. Recommended Mitigations

The application should implement the following security measures:

- Never incorporate untrusted user input directly into CSP response headers.
- Validate and safely construct CSP directives on the server.
- Avoid allowing user-controlled values to modify security-sensitive response headers.
- Use strict CSP configurations with nonces or hashes rather than relying on `'unsafe-inline'`.
- Apply appropriate output encoding to reflected user input.
- Avoid dynamically constructing security policies from untrusted query parameters.

## 12. Final Result

The lab was solved by combining a reflected XSS vulnerability with CSP policy injection.

My initial approach was to submit both the XSS payload and CSP injection through the search box. However, the ampersand was encoded as `%26`, causing the entire input to remain inside the `search` parameter.

After understanding how URL query parameters are separated, I manually constructed the URL using two independent parameters:

- `search` contained the reflected XSS payload.
- `token` contained the injected CSP directive.

By injecting:

```text
;script-src-elem 'unsafe-inline'
```

I was able to introduce a more specific CSP directive that permitted inline script elements.

The injected script:

```html
<script>alert(1)</script>
```

then executed successfully.

**Final outcome: Lab Solved.**
