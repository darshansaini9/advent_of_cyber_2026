# Day 7: How Phishing Websites Work

**Room:** Advent of Cyber 2026, Day 7
**Platform:** TryHackMe
**Focus:** How a browser loads a web page, how HTTP requests work, and what a phishing site collects

## Overview

Phishing emails usually lead to a web page built to look legitimate. The room walks through how that page reaches a browser, what the browser builds from it, and what happens when a user submits a form. Understanding these steps helps analysts recognise suspicious sites and interpret web traffic in logs.

## Concepts

### Building a web page
- **HTML** defines structure and content using tags such as `<h1>`, `<p>`, and `<img>`.
- **CSS** defines appearance, such as colours, fonts, and layout.
- **JavaScript** adds behaviour and interactivity, such as animations and form handling.
- A page's source code shows what the browser is actually built from, which can differ from what the user sees.

### Finding the server
- **DNS** translates a domain name into an IP address. Browsers need the IP address to connect.
- **HTTPS** is HTTP over an encrypted connection. The requests and responses have the same structure, but the traffic cannot be read in transit.

### Requests and responses
- **GET** requests a page, such as when someone opens a link.
- **POST** sends data to the server, such as when someone submits a form.
- **Headers** add details to a request or response. The **User-Agent** header describes the browser and operating system making the request.
- **Status codes** show the outcome. For example, `200` means OK and `404` means Not Found.

## How the attack flowed
1. A user clicks a link in a phishing email.
2. The browser resolves the domain through DNS and connects to the server.
3. The browser sends a GET request and receives the page.
4. The user submits the form, which sends a POST request containing their details.

## Defensive takeaways
- Check the domain carefully before entering any information. Lookalike domains are common.
- Look at where a form submits data, not just how the page looks.
- Web server logs record requests, methods, status codes, and user agents. These help investigators spot suspicious activity.
- A padlock or HTTPS does not prove a site is legitimate. It only means the connection is encrypted.
