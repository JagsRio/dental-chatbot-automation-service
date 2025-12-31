# Dental Automation with Selenium (VB.NET)

Automates interactions with a web-based chat system using **Selenium WebDriver** in **VB.NET**. This project demonstrates how to automate a multi-step chat workflow, process entities, and handle dynamic questions in a structured and maintainable way.

---

## 🚀 Features

- Launches **Chrome or Firefox browsers** in automated mode.
- Navigates to a configurable **homepage URL**.
- Opens a **chat window** and switches to the chat iframe.
- Clicks **Service Inquiry** and other chat buttons.
- Reads incoming messages and responds according to a **predefined question list**.
- Sends messages automatically using Selenium's **element interactions**.
- Handles **end-of-chat logic**, refreshes pages, and continues processing entities.
- Maintains logs using **NLog** for debugging and processing information.
- Fully modular and safe for demonstration purposes (no sensitive data included).

---

## ⚙️ Technologies

- **Language:** VB.NET  
- **Automation Framework:** Selenium WebDriver  
- **Browsers Supported:** Chrome, Firefox  
- **Logging:** NLog  
- **Data Handling:** DataTables for entity processing  

---

## 📂 Structure

- `ChatBotAutomation.vb` – Main automation script containing:
  - Browser initialization
  - Chat window interaction
  - Entity processing loop
  - Question-answer automation (ProcessQuestions1To6)
- Configuration placeholders for:
  - Default URL
  - Chrome profile
  - Download location
  - Email addresses
  - Entity sample data

---

## 📝 How It Works

1. **Setup browser:** Opens Chrome or Firefox with a user profile and download directory.
2. **Navigate to site:** Goes to the predefined homepage.
3. **Open chat window:** Clicks "Chat with us" and switches to the chat iframe.
4. **Service Inquiry:** Clicks on the "Service Inquiry" button.
5. **Process Questions:** Reads messages, matches them with a question list, and sends responses automatically.
6. **Summary / Email:** Handles optional summary requests and email submission logic.
7. **Close chat & refresh:** Closes the chat, navigates back, and processes the next entity.
8. **Logging:** Writes detailed logs for debugging and process tracking.

---

## 🔒 Read‑Only Usage Notice

This repository is provided **solely for evaluation by potential employers**.  
You may **view** and **review** the code to assess engineering ability.

All other actions are **not permitted**, including:

- Reuse or modification  
- Redistribution or publication  
- Integration into any software  
- Commercial or operational use  
- Automation of any real‑world systems  

A full license file in this repository reinforces these restrictions.

---

## 📌 Notes

This code is intentionally incomplete and non‑functional.  
Its purpose is to demonstrate **architecture**, **coding style**, and **automation expertise**, not to operate against any real software.
