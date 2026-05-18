# 🚨 Amazon Price Tracker with Automated Email Alerts

A Python-based web scraping application built in Google Colab that monitors the price of the **OnePlus 13R** smartphone on Amazon.in and sends real-time email alerts using secure SMTP protocols when the price hits a target budget.

---

## 🚀 Features
* **Live Web Scraping:** Extracts product titles and real-time prices from Amazon using `BeautifulSoup` and `requests`.
* **Smart String Cleaning:** Automatically handles raw price strings (e.g., converts text like `"41,999."` into a clean Python integer `41999` for numeric evaluation).
* **Automated SMTP Mailer:** Connects securely to Gmail's SMTP server via TLS encryption (`smtplib`) using an authenticated Google App Password.
* **HTML Email Templates:** Delivers native, responsive HTML email drop alerts containing robust clickable links leading straight back to the product page.

---

## 🛠️ Tech Stack & Libraries
* **Language:** Python 3
* **Environment:** Google Colab
* **Scraping:** `BeautifulSoup4`, `requests`
* **Automation & Emailing:** `smtplib`, `email.mime`

---

## 📋 Code Architecture

The script operates in three simple phases:
1. **Extraction:** Disguises the automated script with standard browser headers (`user-agent`) to safely fetch the HTML elements from the live Amazon store page.
2. **Trigger Logic:** Checks the extracted price against a pre-configured target budget threshold:
   ```python
   target_budget = 42000
   if clean_price <= target_budget:
       send_price_alert(clean_price)