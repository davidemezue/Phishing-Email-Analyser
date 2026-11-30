# Phishing Email Analyser

## Lab Objective
Create a client-side web application that allows users to paste suspicious emails and receive an explainable risk score. The goal is to provide a safe way to analyze potential threats without compromising privacy, as the tool runs entirely locally in the browser.

## Lab Purpose
A phishing attack is a type of cyber attack designed to steal personal information like bank details, usernames, and passwords, or to simply cause harm. 

Phishing is primarily carried out through email. Because these attacks are so common, it is very important to be able to analyze and identify a phishing email safely. This tool acts as an educational triage tool to help users spot common warning signs.

## How This Was Built
This entire project was built using **Cline Desktop**, an AI-based coding agent. I provided Cline with a prompt, and it generated the HTML, CSS, and JavaScript for the entire application. 

While Cline built the code, the tool itself uses static, fixed-point logic (not AI) to analyze the text. When you paste an email, it gives a rating and explains *why* it thinks it is a phishing email by highlighting the different indicators and the specific rules that were triggered.

## Features
- **Privacy First:** Analysis runs 100% locally in your browser using plain JavaScript. There are no servers, no APIs, and no tracking. The email text never leaves your device.
- **Explainable Scoring:** The score (0-100) is simply the total of fixed point values of every rule that matched. There is no hidden weighting or mystery.
- **Risk Ratings:** Emails are graded as Low Risk (0-29), Suspicious (30-64), or High Risk (65-100).
- **No Dependencies:** Built with vanilla HTML, CSS, and JS. No build steps, no databases.

## How to Run Locally
1. Clone or download this repository.
2. Open the `index.html` file. 
3. The website will start running in your browser immediately. 

*Note: It is running locally, but you can take this folder and host it on a platform like GitHub Pages or Vercel to access it from anywhere in the world.*

## Honest Limitations
Keyword and pattern matching cannot deliver a guaranteed judgment either way. Attackers constantly change their wording, and legitimate emails can occasionally look suspicious. Treat every result as a prompt for careful verification - never as proof. Never click suspicious links or open attachments just to test them.
