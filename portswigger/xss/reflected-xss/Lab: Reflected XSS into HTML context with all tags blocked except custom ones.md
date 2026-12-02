# Lab: Reflected XSS into HTML Context with All Tags Blocked Except Custom Ones

## Overview


## Lab Details

- **Platform:** PortSwigger Web Security Academy
- **Lab:** Reflected XSS into HTML context with all tags blocked except custom ones
- **Difficulty:** Practitioner
- **Lab URL:** [Open Lab on PortSwigger](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-all-standard-tags-blocked)

---
## 1. Initial Investigation

I started by exploring how the application handled user-controlled input through its search functionality.

My first attempt was to inject a simple HTML heading:

```html
<h1>hello</h1>
```

However, the application did not render the HTML as expected.

![Initial HTML injection attempt](https://github.com/user-attachments/assets/0b511926-6a4a-4cf8-b30f-ceb81c0b1054)

I then tried a basic JavaScript execution payload:

```html
<script>alert(1)</script>
```

This attempt also failed.

![Script injection attempt](https://github.com/user-attachments/assets/995c2fa5-f5b7-491a-a4ea-9c61d3b05e8e)

The application indicated that the injected HTML tags were not allowed.

![Blocked HTML tag response](https://github.com/user-attachments/assets/9bd7a12f-4193-40c0-b9b5-0e5afbfa1cd5)

This suggested that the application was applying restrictions to HTML tags, so injecting standard HTML elements or script tags was not going to work.

---

## 2. Testing Custom HTML Elements

Since standard HTML tags were being blocked, I explored whether the application allowed custom HTML elements.

I tried injecting a custom element with a mouse event handler:

```html
<custom-tag onmouseover='alert("xss")'>
```

![Custom HTML tag injection](https://github.com/user-attachments/assets/9e3e69e5-c155-48e3-8745-85989c0a10cd)

This approach worked. Moving the mouse over the injected element triggered the JavaScript alert.

![Successful XSS alert using custom tag](https://github.com/user-attachments/assets/1df5f7fe-a2f7-4449-be03-42ec222fcd63)

However, this required the victim to manually move their mouse over a specific area of the page.

I wanted to find a way to trigger JavaScript without requiring that additional interaction.

---

## 3. Finding an Alternative Event Trigger

I switched to the `onfocus` event instead of `onmouseover`.

The following payload was injected into the search field:

```html
<custom-tag onfocus='alert(document.cookie)' id='x' tabindex="1">
```

![Injecting the focus-based XSS payload](https://github.com/user-attachments/assets/f39ef7a4-d435-4726-9729-3741cfcb4edb)

There were three important attributes in this payload:

- `onfocus`: Executes JavaScript when the element receives focus.
- `id="x"`: Assigns an identifier to the injected element.
- `tabindex="1"`: Makes the custom element focusable.

### Triggering the Focus Event

After injecting the payload, I appended `#x` to the application URL.

![URL with the x fragment identifier](https://github.com/user-attachments/assets/2f02cc5d-e1f9-4326-8028-540ce5acc6c2)

The browser used the fragment identifier to target the element with `id="x"`. Since the element was focusable, fragment navigation caused it to receive focus and trigger its `onfocus` event.

The JavaScript alert appeared successfully.

![Successful focus-based XSS execution](https://github.com/user-attachments/assets/ca8bb721-b666-4cf8-b3bf-6e4dd600cea7)

This approach allowed the event to be triggered through browser navigation without requiring the victim to hover over the element.

---

## 4. Building the Exploit Using the Exploit Server

The next step was to automate the attack using the PortSwigger Exploit Server.

I placed the following JavaScript in the body of the exploit server response:

```html
<script>
location="https://0a57004e037f73ef81731ca2007400b7.web-security-academy.net/?search=%3Ccustom-tag+onfocus%3D%27alert%28document.cookie%29%27+id%3D%27x%27+tabindex%3D%221%22%3E#x"
</script>
```

![Exploit server payload configuration](https://github.com/user-attachments/assets/92060497-c7b4-4a0e-b885-dd4d73ca83dd)

The script redirects the browser to the vulnerable application with our URL-encoded XSS payload in the search parameter and `#x` appended to the URL.

### Delivering the Exploit

After saving the exploit, I used the available exploit server functionality to deliver it to the victim.

![Storing and delivering the exploit](https://github.com/user-attachments/assets/4731d26f-1e4c-4b67-a750-f2f4d2e43f4a)

When the victim visited the exploit URL, the browser was redirected to the vulnerable application. The injected custom element received focus, triggering the JavaScript event handler.

---

## 5. Lab Completion

The exploit worked successfully, and the PortSwigger Web Security Academy confirmed that the lab was solved.

![PortSwigger lab successfully solved](https://github.com/user-attachments/assets/cd9abadb-23a4-48d4-98c9-197e445736ca)

---

## 6. Technical Understanding

This lab demonstrated how reflected XSS can still be exploited even when an application blocks standard HTML tags.

The important observations were:

1. Standard HTML elements such as `<h1>` and `<script>` were blocked.
2. Custom HTML elements were accepted.
3. JavaScript event handlers could be attached to the custom element.
4. The `onmouseover` approach worked but required user interaction.
5. Using `onfocus` with a focusable element provided an alternative trigger.
6. The URL fragment identifier `#x` allowed the browser to target the injected element.
7. The Exploit Server was used to automate the delivery of the attack.

## 7. Remediation

- Avoid reflecting untrusted input into HTML contexts.
- Use context-aware output encoding.
- Prefer safe DOM APIs such as `textContent` when displaying user-controlled text.
- If custom HTML is required, use a strict allowlist-based HTML sanitizer.
- Do not rely solely on blocking standard HTML tags as an XSS prevention mechanism.
- Implement Content Security Policy as an additional security layer.

## 8. Key Learnings

- Blocking standard HTML tags does not necessarily prevent XSS.
- Custom HTML elements can still carry executable event handlers.
- Understanding browser focus behavior can reveal alternative XSS execution paths.
- URL fragment identifiers can be useful when targeting focusable DOM elements.
- Exploit Servers can help automate the delivery of reflected XSS payloads.
- Finding a working payload is only one part of the process; understanding how to trigger it reliably is equally important.

## References

- [PortSwigger - Cross-Site Scripting](https://portswigger.net/web-security/cross-site-scripting)
- [PortSwigger - Reflected XSS](https://portswigger.net/web-security/cross-site-scripting/reflected)
- [MDN - HTML tabindex](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex)
- [MDN - URL fragments](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment)

---

**Disclaimer:** This writeup documents testing performed in an authorized PortSwigger Web Security Academy lab.
