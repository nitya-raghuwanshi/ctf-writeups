# Advent of Cyber Day 7- Home (Page) Alone
**Date**: 2026-12-8
**Time Spent**: 30 min
**Platform**: TryHackMe

## Goal
Focus on the suspicious URL inside the phishing email and figure out who was behind it.

## Concepts
1. HTML (HyperText Markup Language): Defines the structure of web pages, such as text blocks, buttons and images.
   - It wraps content in tags like ``<h1>``, ``<p>`` and ``<img>``.
   - Tags label each piece of content and tell the browser what it is.
2. CSS (Cascading Style Sheets): Defines the style of HTML elements, such as colours, fonts, sizes, alignment and backgrounds.
3. JavaScript: It is at the core of modern websites and makes them interactive.
   - It powers features such as pop-ups, notifications and many animations and sounds.

## What happens when you open a website?
1. A DNS resolver converts the human-readable domain name into a machine-readable IP address.
   - Once your browser finds the website's IP address, it connects to it.
2. Your browser sends a request, such as "give me the ``/confirm`` page".
3. The website's server creates a response containing the HTML, CSS and JavaScript for that page.
4. Your browser reads the response and displays the page.

## What I learnt
- HTML gives a page its structure, CSS its style and JavaScript its behaviour.
- Opening a website involves finding its IP address, sending a request and receiving a response.
- A page can look genuine and still be fake, because its appearance can be copied.
- Check the domain name in the URL before entering any details.