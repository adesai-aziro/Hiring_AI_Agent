# Project Setup Guide

This guide explains how to set up your Python project, including virtual environment creation, dependency installation with [uv](https://github.com/astral-sh/uv), and environment variable configuration with the required API keys and cookies.

---

## 1. Environment Setup

**Create and activate a Python virtual environment using uv:**

uv venv
.venv\Scripts\activate

text

**Install all dependencies:**

uv sync

text

---

## 2. Environment Variables

**Create a `.env` file in the project root with the following content:**

GEMINI_API_KEY=
SERPER_API_KEY=
LINKEDIN_COOKIE=
CREWAI_TRACING_ENABLED=true

text

Fill in the values as described below.

---

## 3. How to Obtain Your Keys and Cookies

### GEMINI_API_KEY
- Go to Google Studio and Generate and copy your API key.

### SERPER_API_KEY
- Sign up at [serper.dev](https://serper.dev).
- Generate your API key and copy it.

### LINKEDIN_COOKIE
To get your LinkedIn `li_at` cookie:

1. Log in to your [LinkedIn](https://linkedin.com) account using Chrome.
2. Right-click anywhere and choose **Inspect** to open DevTools.
3. Navigate to the **Application** tab.
4. Under **Storage**, expand **Cookies** and select `https://www.linkedin.com`.
5. In the cookie table on the right, find the **li_at** key.
6. Copy its **Value** and put it into `LINKEDIN_COOKIE` in your `.env`.

---

**Example `.env` file:**

GEMINI_API_KEY=sk-xxxxxxxxxxxxxxxx
SERPER_API_KEY=xxxxxxxxxxxxxxxxxx
LINKEDIN_COOKIE=AQEDxxxxxxxxxxxxxxxx
CREWAI_TRACING_ENABLED=true

text

---

## 4. Running the Application

Start your application according to your project’s documentation, for example:

python main.py

text

---

**Security Reminder:**  
Never share your actual `.env` file or secrets publicly or commit them to version control.
