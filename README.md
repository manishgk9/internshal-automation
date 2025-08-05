# 🚀 Internshala Job Automation

# Video Demo


https://github.com/user-attachments/assets/caec9c00-a159-4b7c-9d8e-53bad5e7dc72


A fully automated Python-based scraper and job applier for [Internshala.com](https://internshala.com), powered by Selenium and Gemini AI.

**📦 GitHub**: [manishgk9/internshal-automation](https://github.com/manishgk9/internshal-automation/)

---

## ✨ Features

- 🔐 **Login with cookie reuse** — No need to log in every time!
- 🤖 **Auto-fill application forms** — Even handles complex custom questions.
- 💬 **Gemini AI integration** — Generates cover letters and answers for dynamic job application questions.
- 🔍 **Search internships or jobs** using keywords like `"python developer"`.
- ⚙️ **Human-like behavior** — Random sleep to avoid bot detection.
- 📄 **Configurable credentials and token** — Clean modular setup.

---

## 📂 File Structure

```bash
internshala_automation/
├── __init__.py
├── internshala_scraper.py  # Main class: InternShalaScraper
├── credentials.py          # Store your email/password/token safely
├── requirements.txt        # Python dependencies
├── README.md               # You are here!
└── internshala_cookies.pkl # Auto-saved after first login (optional)
```

---

## 🔧 Setup

### 1. Clone the Repository

```bash
git clone https://github.com/manishgk9/internshal-automation.git
cd internshal-automation
```

### 2. Install Requirements

```bash
pip install -r requirements.txt
```

### 3. Setup Credentials

Create a `credentials.py` file like below:

```python
internshala_credentials = {
    "email": "your_email@example.com",
    "password": "your_password",
    "token": "your_gemini_api_key"  # Gemini AI for cover letter and Q&A
}
```

---

## 🚀 Usage Demo

```python
from credentials import internshala_credentials

Email = internshala_credentials['email']
Password = internshala_credentials['password']
Token = internshala_credentials['token']

from internshala_scraper import InternShalaScraper

internshala_bot = InternShalaScraper(
    username=Email,
    password=Password,
    save_cookie=True,           # Reuse cookie to avoid logging in again
    gimini_token=Token          # Use Gemini AI to auto-generate answers
)
```

---

### 🔍 Search Jobs or Internships

```python
results = internshala_bot.search_internship_or_job("python developer")
for job in results:
    print(job["title"], job["url"])
```

---

### ✍️ Apply to a Job by URL

```python
internshala_bot.apply_job_or_int(
    "https://internshala.com/job/detail/remote-junior-python-developer-job-at-codezero2pi-solution-opc-private-limited1754289968"
)
```

Output:

```
[✔] Cookies loaded from internshala_cookies.pkl
|................................................|
Confirm availability is required!
Sending request to Gemini here...
the application submitted successfully..
```

---

## 📌 Important Notes

- ✅ Cookie is stored locally after first login (as `internshala_cookies.pkl`).
- 🧠 Gemini is used to:

  - Generate **cover letters**
  - Answer **custom job questions**

- 🛡️ Human-like random sleep time is added to avoid detection.

---

## 🧠 Gemini AI Integration

Gemini receives:

```json
{
  "cover_latter": "",
  "questions": [
    {
      "unique_id": "radio1",
      "label": "Confirm your availability",
      "value": "yes"
    },
    { "unique_id": "...", "label": "...", "value": "..." }
  ]
}
```

And it auto-fills the application form based on your profile.

---

## ✅ Sample Job Result

```json
{
  "id": "2843024",
  "employment_type": "job",
  "title": "Junior Python Developer",
  "url": "https://internshala.com/job/detail/remote-junior-python-developer-job-at-codezero2pi-solution-opc-private-limited1754289968",
  "company_name": "Codezero2pi Solution (OPC) Private Limited",
  "locations": ["Work from home"],
  "salary": "₹ 4,00,000 - 6,00,000",
  "experience": "1 year(s)"
}
```

---

📚 Educational Purpose Only
This project is developed solely for educational and research purposes. It demonstrates how automation, scraping, and AI (like Gemini) can be integrated for job search use cases, including:

Scraping internship/job listings

Auto-filling and submitting applications

Leveraging AI models for decision-making

⚠️ Disclaimer:
This tool is not intended for use on real-world platforms without permission.
Using automation to interact with third-party websites may violate their Terms of Service.

By using this project, you agree to take full responsibility and comply with all legal and ethical guidelines by own.

## 🤝 Contributing

Pull requests are welcome. If you have feature suggestions or bugs, feel free to open issues.

---

## 🧾 License

MIT License. Use responsibly. This is intended for educational and personal automation only.

---

## 🧠 Author

**Manish Yadav**
🔗 [GitHub](https://github.com/manishgk9) | 🌐 Internshala: Automation 😎

```
