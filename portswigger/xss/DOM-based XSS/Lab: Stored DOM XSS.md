
# Lab: Stored DOM XSS

## Overview

- **Platform:** PortSwigger Web Security Academy
- **Category:** Cross-Site Scripting (XSS)
- **Type:** Stored DOM XSS
- **Difficulty:** Practitioner
- **Status:** Solved

---

## 1. Initial Investigation

The first thing I wanted to understand was how the application processed user-controlled input.

I started by exploring different places where I could inject HTML. The comment functionality seemed like a good starting point.

I submitted the following comment:

```html
<h1>hello</h1>
```

### Comment Submission

![Submitting the initial HTML comment](https://github.com/user-attachments/assets/a77ee1a7-b10f-4b03-b2b5-5dcec5de52be)

### Application Response

However, after submitting the comment, the application rendered it unexpectedly. Only the opening `<h1>` tag and the text `hello` appeared as visible text rather than the entire input being rendered as a heading.

![Initial comment rendering](https://github.com/user-attachments/assets/57684f28-0e8f-4cb5-88a8-b0d9065940a5)

This suggested that the application was handling or parsing the submitted HTML in an unexpected way.

---

## 2. Understanding the HTML Parsing Behavior

To investigate further, I modified the input:

```html
<h1><h1>hello</h1>
```

This time, the first `<h1>` tag appeared as text, while `hello` was actually rendered as an H1 heading.

![Modified HTML injection payload](https://github.com/user-attachments/assets/ddead51b-7793-48f1-991e-f17d320b06e8)

![Unexpected HTML rendering](https://github.com/user-attachments/assets/1dcef6fc-8de9-4252-8a65-187c8ff917a6)

This indicated that the browser was interpreting the resulting markup in an unexpected way.

It also suggested that HTML injection was possible and that the application's handling of HTML elements was insufficient.

---

## 3. Exploitation

After understanding the parsing behavior, I moved on to testing whether JavaScript execution was possible.

I used the following payload:

```html
<><img src="x" onerror="alert(1)">
```

The image source was intentionally invalid. This caused the browser to trigger its `error` event, which then executed the JavaScript inside the `onerror` handler.

### Payload Submission

![Submitting the XSS payload](https://github.com/user-attachments/assets/cbba42d3-a95b-4369-a4f2-2bc0774f27a6)

### Successful JavaScript Execution

Upon submitting the comment, the browser displayed the alert box.

![JavaScript alert proving XSS execution](https://github.com/user-attachments/assets/b3fbeebd-89bb-47d3-a3f9-391abdd4ef58)

**The payload successfully executed JavaScript, confirming the vulnerability.**

---

## 4. Lab Completion

The PortSwigger Web Security Academy lab confirmed successful completion.

![PortSwigger lab solved](https://github.com/user-attachments/assets/a3831a37-6414-47b7-bdb8-695c9dd3fd8f)

---

## 5. Root Cause

The vulnerability involved unsafe handling of user-controlled comment content in a DOM-based HTML parsing context.

The application allowed attacker-controlled markup to reach the browser without sufficiently safe handling, allowing an injected image element and its event handler to execute.

---

## 6. Impact

In a real-world application, stored DOM XSS could allow an attacker to execute JavaScript in the browser of users who view the affected content.

Depending on the application's security controls and user privileges, this could potentially lead to:

- Unauthorized actions on behalf of users.
- Exposure of sensitive information accessible to the page.
- Manipulation of page content.
- Abuse of authenticated user sessions.

---

## 7. Remediation

- Avoid inserting untrusted input using unsafe HTML parsing methods.
- Prefer `textContent` over `innerHTML` when displaying user-generated text.
- If HTML content is required, use a well-maintained HTML sanitization library.
- Apply context-aware output encoding.
- Use Content Security Policy as an additional defensive layer.

---

## 8. Key Learnings

- Investigating how user input is processed can reveal unexpected parsing behavior.
- Browser HTML parsing can produce unexpected results with malformed markup.
- Invalid image sources can trigger error event handlers.
- Stored DOM XSS can occur when attacker-controlled data reaches an unsafe DOM sink.
- Understanding the application's input-processing behavior is just as important as finding a working payload.

---

## References

- [PortSwigger - DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based)
- [OWASP - DOM-based XSS Prevention](https://owasp.org/www-community/attacks/DOM_Based_XSS)

---

**Disclaimer:** This writeup documents testing performed in an authorized PortSwigger Web Security Academy lab.
