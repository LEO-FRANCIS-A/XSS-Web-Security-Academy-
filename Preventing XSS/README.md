# 🛡️ XSS Prevention & Defense

> **Understand the vulnerability. Explore the attack. Learn the defense.**

## 📌 Introduction

Cross-Site Scripting (XSS) is a web application vulnerability that allows attackers to inject malicious scripts into web pages viewed by other users.

Preventing XSS requires applications to handle user-controlled data safely before displaying or executing it in a browser.

This guide covers the fundamental principles and commonly used techniques for preventing and mitigating XSS vulnerabilities.

---

## 📚 Table of Contents

1. [Core Principles of XSS Prevention](#-core-principles-of-xss-prevention)
2. [Encoding Data on Output](#1-encoding-data-on-output)
3. [Validating Input on Arrival](#2-validating-input-on-arrival)
4. [Allowing Safe HTML](#3-allowing-safe-html)
5. [Preventing XSS Using Template Engines](#4-preventing-xss-using-template-engines)
6. [Preventing XSS in PHP](#5-preventing-xss-in-php)
7. [Preventing XSS Client-Side in JavaScript](#6-preventing-xss-client-side-in-javascript)
8. [Preventing XSS in jQuery](#7-preventing-xss-in-jquery)
9. [Mitigating XSS Using Content Security Policy (CSP)](#8-mitigating-xss-using-content-security-policy-csp)
10. [Security Testing](#-security-testing)

---

## 🔐 Core Principles of XSS Prevention

XSS prevention generally relies on two primary layers of defense:

- **Encode data on output**
- **Validate input on arrival**

Both techniques help prevent untrusted input from being interpreted as executable code.

---

## 1. Encoding Data on Output

Output encoding is one of the most important defenses against XSS.

Whenever user-controlled data is inserted into a web page, it must be encoded according to the context in which it is being used.

Different contexts require different encoding techniques.

### HTML Context

When inserting user input into HTML, special characters should be converted into HTML entities.

| Character | Encoded Value |
|---|---|
| `<` | `&lt;` |
| `>` | `&gt;` |

For example:

```html
&lt;script&gt;alert(1)&lt;/script&gt;
```

The browser displays the content as text instead of interpreting it as an HTML script element.

### JavaScript String Context

When user input is inserted into a JavaScript string, non-alphanumeric characters should be Unicode-escaped.

| Character | Unicode-Escaped Value |
|---|---|
| `<` | `\u003c` |
| `>` | `\u003e` |

This prevents special characters from interfering with the JavaScript string or changing its intended structure.

### Multiple Layers of Encoding

Some contexts require more than one layer of encoding.

For example, consider user input inserted into a JavaScript event handler inside an HTML attribute:

```html
<a href="#" onclick="x='This string needs two layers of escaping'">test</a>
```

In this situation, both JavaScript and HTML contexts must be considered.

The input must first be Unicode-escaped for the JavaScript context and then HTML-encoded for the surrounding HTML context.

**Key takeaway:** Always identify the output context before choosing an encoding method.

---

## 2. Validating Input on Arrival

Input validation means checking user-provided data as soon as it is received by the application.

Although output encoding is a primary XSS defense, input validation provides an additional layer of protection.

### Examples of Input Validation

**1. URL Validation**

If a user submits a URL that will later appear in a response, validate that it uses a safe protocol, such as:

- `http`
- `https`

This helps prevent harmful protocols such as `javascript:` or `data:` from being accepted.

**2. Numeric Validation**

If an application expects a numeric value, validate that the supplied input actually contains an integer.

**3. Character Validation**

Restrict input to the characters expected for that particular field.

### Whitelisting vs. Blacklisting

Input validation should generally use **whitelisting rather than blacklisting**.

| Whitelisting | Blacklisting |
|---|---|
| Allows only explicitly approved values. | Attempts to identify and block harmful values. |
| Defines what is permitted. | Defines what is prohibited. |
| More reliable for strict validation. | Can be bypassed by unexpected or obfuscated input. |

For example, instead of maintaining a list of harmful URL protocols, allow only `http` and `https`.

**Key takeaway:** Accept only what the application expects instead of trying to identify every possible harmful input.

---

## 3. Allowing Safe HTML

Some applications allow users to submit HTML content.

For example, a blogging platform might allow users to include limited HTML markup in comments or posts.

However, allowing arbitrary HTML can introduce XSS vulnerabilities.

### Why Filtering HTML Is Difficult

A common approach is to create a whitelist of permitted HTML tags and attributes while blocking potentially dangerous ones.

However, browser parsing differences and techniques such as Mutation XSS can make custom HTML filtering difficult to implement securely.

### Using HTML Sanitization Libraries

Instead of implementing custom filtering logic, applications can use established sanitization libraries.

One example is **DOMPurify**.

DOMPurify filters potentially dangerous HTML and helps ensure that user-provided markup is safer to insert into a page.

However, sanitization libraries can also have vulnerabilities. They should be kept updated with security patches.

**Key takeaway:** Avoid accepting arbitrary HTML whenever possible. If HTML support is necessary, use a maintained sanitization library rather than relying on custom filtering.

---

## 4. Preventing XSS Using Template Engines

Modern web applications often use template engines to dynamically generate HTML pages.

Examples include:

- Twig
- Freemarker
- Jinja
- React

Many template engines provide built-in escaping mechanisms for handling user-controlled data.

### Example: Twig

Twig provides an `e()` filter that can encode output according to a specified context.

```twig
{{ user.firstname | e('html') }}
```

Here, the `e('html')` filter applies HTML escaping to the user's first name before it is displayed.

### Automatic Escaping

Some template engines and frameworks, such as Jinja and React, automatically escape dynamic content by default.

This helps prevent many common XSS vulnerabilities.

However, developers should understand the escaping behavior of their chosen framework and review how it handles different output contexts.

**Important:** Directly concatenating user input into template strings can introduce Server-Side Template Injection (SSTI) vulnerabilities.

---

## 5. Preventing XSS in PHP

PHP provides built-in functionality for encoding special characters before inserting user-controlled data into HTML.

### Using `htmlentities()`

The `htmlentities()` function converts applicable characters into HTML entities.

Example:

```php
<?php
echo htmlentities($input, ENT_QUOTES, 'UTF-8');
?>
```

The function accepts three important arguments:

| Argument | Purpose |
|---|---|
| `$input` | The user-provided input string. |
| `ENT_QUOTES` | Encodes both single and double quotes. |
| `'UTF-8'` | Specifies the character encoding. |

This is useful when displaying untrusted input in an HTML context.

### JavaScript String Context in PHP

When inserting user input into a JavaScript string, HTML encoding alone is not sufficient.

The input must be Unicode-escaped to protect the JavaScript context.

PHP does not provide a dedicated built-in API for this particular Unicode-escaping operation, so a helper function can be used.

Example:

```php
<?php
function jsEscape($str) {
    $output = '';
    $str = str_split($str);

    for ($i = 0; $i < count($str); $i++) {
        $chrNum = ord($str[$i]);
        $chr = $str[$i];

        if ($chrNum === 226) {
            if (isset($str[$i + 1]) && ord($str[$i + 1]) === 128) {
                if (isset($str[$i + 2]) && ord($str[$i + 2]) === 168) {
                    $output .= '\u2028';
                    $i += 2;
                    continue;
                }

                if (isset($str[$i + 2]) && ord($str[$i + 2]) === 169) {
                    $output .= '\u2029';
                    $i += 2;
                    continue;
                }
            }
        }

        switch ($chr) {
            case "'":
            case '"':
            case "\n":
            case "\r":
            case "&":
            case "\\":
            case "<":
            case ">":
                $output .= sprintf("\\u%04x", $chrNum);
                break;

            default:
                $output .= $str[$i];
                break;
        }
    }

    return $output;
}
?>
```

### Using the Function

```php
<script>
    x = '<?php echo jsEscape($_GET['x'])?>';
</script>
```

The `jsEscape()` function converts potentially problematic characters into Unicode escape sequences before inserting the value into a JavaScript string.

Alternatively, a suitable template engine can be used to handle output escaping.

---

## 6. Preventing XSS Client-Side in JavaScript

JavaScript applications also need to handle untrusted input safely when dynamically generating HTML or JavaScript content.

JavaScript does not provide a dedicated built-in HTML encoding API, so an encoding function can be used.

### HTML Encoding in JavaScript

Example:

```javascript
function htmlEncode(str) {
    return String(str).replace(/[^\w. ]/gi, function(c) {
        return '&#' + c.charCodeAt(0) + ';';
    });
}
```

This function converts special characters into HTML entities.

### Using the Function

```javascript
document.body.innerHTML = htmlEncode(untrustedValue);
```

The input is encoded before being assigned to `innerHTML`, helping prevent it from being interpreted as executable HTML.

### Unicode Escaping in JavaScript

When user input is inserted into a JavaScript string, Unicode escaping can be used.

Example:

```javascript
function jsEscape(str) {
    return String(str).replace(/[^\w. ]/gi, function(c) {
        return '\\u' + ('0000' + c.charCodeAt(0).toString(16)).slice(-4);
    });
}
```

### Using the Function

```javascript
document.write('<script>x="' + jsEscape(untrustedValue) + '";<\/script>');
```

This function converts special characters into Unicode escape sequences before they are inserted into the JavaScript string.

**Key takeaway:** HTML encoding and JavaScript Unicode escaping serve different purposes. Choose the technique according to the context in which the input is inserted.

---

## 7. Preventing XSS in jQuery

One common source of XSS vulnerabilities in jQuery applications occurs when untrusted input is passed into a jQuery selector.

For example, developers sometimes use `location.hash` and pass its value directly into a selector.

If the input is interpreted as HTML, it can introduce an XSS vulnerability.

### jQuery Selector Handling

jQuery has introduced changes to its selector logic to reduce this risk.

Its selector logic checks whether the input begins with a hash or an HTML opening character. HTML parsing behavior can still be relevant when untrusted input is passed to selectors.

If untrusted data must be used in a jQuery selector, ensure that it is handled safely and correctly escaped.

The `jsEscape()` function discussed in the JavaScript section can be used for the relevant JavaScript string context.

**Key takeaway:** Never assume that user-controlled values from sources such as `location.hash` are safe to pass directly into jQuery selectors.

---

## 8. Mitigating XSS Using Content Security Policy (CSP)

Content Security Policy (CSP) is an additional security mechanism that helps reduce the impact of XSS vulnerabilities.

It acts as a **last line of defense**. CSP does not replace proper output encoding or input validation.

### What Does CSP Do?

CSP allows developers to control which resources a browser is permitted to load and execute.

For example, it can restrict:

- External script loading.
- Inline JavaScript execution.
- The origins from which resources can be loaded.
- Other resource types and browser behaviors.

CSP is commonly configured through an HTTP response header:

```http
Content-Security-Policy
```

### Example CSP Policy

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; frame-src 'none'; base-uri 'none';
```

### Understanding the Policy

| Directive | Purpose |
|---|---|
| `default-src 'self'` | Restricts default resource loading to the same origin. |
| `script-src 'self'` | Allows scripts from the same origin. |
| `object-src 'none'` | Blocks object and plugin content. |
| `frame-src 'none'` | Prevents loading framed content. |
| `base-uri 'none'` | Prevents the use of a base URL. |

This policy helps restrict resource loading and script execution, reducing the opportunities available to an attacker.

### External Script Resources

If an application needs to load external scripts, developers should carefully review the domains they allow.

Allowing an external domain can introduce risk if an attacker can use that domain to load malicious scripts.

Where possible, host scripts on the application's own domain.

### Nonce-Based and Hash-Based CSP

When external or inline scripts need to be permitted, CSP can use hashes or nonces to authorize specific scripts.

**Nonce-based CSP:**

A nonce is a randomly generated value added to an authorized script element.

The browser executes the script only when its nonce matches the value specified in the CSP policy.

Because the nonce is unpredictable and generated by the server, an attacker should not be able to create an authorized script simply by injecting HTML.

**Hash-based CSP:**

A hash-based policy uses a cryptographic hash of an approved script to determine whether it is allowed to execute.

These approaches provide more controlled script execution than broadly allowing inline scripts.

**Key takeaway:** CSP helps limit what an attacker can do if an XSS vulnerability is present, but it should always be used alongside primary XSS prevention techniques.

---

## 🔍 Security Testing

Preventing XSS also requires testing the application to verify that its defenses work correctly.

### Burp Suite Scanner

Burp Scanner can be used to scan web applications for security vulnerabilities, including XSS.

It helps assess whether an application's defenses are working effectively by testing for vulnerabilities using automated scanning techniques.

---

## 🎯 Key Takeaways

| Prevention Technique | Purpose |
|---|---|
| Output Encoding | Prevents user input from being interpreted as executable code. |
| Input Validation | Ensures incoming data matches expected values. |
| Whitelisting | Allows only explicitly approved input. |
| HTML Sanitization | Filters potentially dangerous HTML when user-submitted markup is required. |
| Template Engine Escaping | Safely handles dynamic content in templates. |
| PHP Encoding | Uses functions such as `htmlentities()` to encode HTML output. |
| JavaScript Encoding | Encodes special characters before inserting data into HTML or JavaScript contexts. |
| jQuery Input Handling | Prevents unsafe use of untrusted values in selectors. |
| Content Security Policy | Restricts resource loading and script execution to reduce the impact of XSS. |
| Security Testing | Helps identify vulnerabilities and verify defenses. |

### Final Thoughts

Preventing Cross-Site Scripting requires more than blocking a few HTML tags or filtering suspicious characters.

Developers must understand where user-controlled input enters an application, how it is processed, and the context in which it is eventually displayed.

By combining context-aware output encoding, strict input validation, safe HTML handling, and CSP, applications can significantly reduce their exposure to XSS vulnerabilities.

---

## 📖 References

- PortSwigger Web Security Academy – Cross-Site Scripting Prevention
- PortSwigger – Burp Scanner
- DOMPurify – HTML Sanitization
- Content Security Policy (CSP)
