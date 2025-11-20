# 📝 Jira Automation (Flask + Python Requests)

This project demonstrates how to create Jira issues programmatically using **Python**, the **Requests** library, and a simple **Flask API**.  
It exposes a REST endpoint (`/createJira`) that, when called, creates a new Jira ticket in your Atlassian Jira Cloud instance.

## 🚀 Features
- Uses **Flask** to expose a REST API endpoint.
- Integrates with **Jira Cloud REST API v3**.
- Creates issues with customizable fields (summary, description, project key, issue type).
- Returns the Jira API response in formatted JSON.

## 📦 Requirements
- Python 3.7+
- Libraries:
  - `requests`
  - `flask`

Install dependencies:
```bash
pip install requests
pip install flask
