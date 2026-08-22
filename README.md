# 🌐 Task Automation with Python Scripts — Webpage Title Scraper

**Python Programming Internship — Project 03**
**(CODE ALPHA)**

---

## 👩‍💻 Project Info

| | |
|---|---|
| **Project** | Task Automation with Python Scripts (Webpage Title Scraper) |
| **Prepared by** | Sajida Shaheen |
| **Batch** | 1st August – 30th August |
| **Internship** | Code Alpha |

---

## 📌 Project Description

This project automates a small, real-life repetitive task using Python. Instead of manually opening a webpage and copying its title, this script fetches the HTML content of a fixed website using the `requests` library, extracts the page title using regular expressions (`re`), and saves it into a text file automatically.

This project uses Python concepts such as **HTTP requests, regular expressions, exception handling, and file handling**. It demonstrates how small everyday tasks can be automated to save time and effort, which is one of the core practical applications of Python programming.

---

## ✨ Main Features

- 🌍 Fetches the HTML content of a fixed webpage using the `requests` library.
- ⚠️ Handles errors gracefully if the webpage fails to load.
- 🔍 Extracts the page title using regex pattern matching.
- 🖥️ Displays the extracted title on the console.
- 💾 Saves the website URL and its title into a `.txt` file automatically.
- 🧩 Uses a simple and reusable function-based structure.

---

## 🎯 Objective

The main objective of this project is to demonstrate how Python can be used to automate simple, repetitive real-world tasks — specifically web scraping and file handling — by extracting useful information (a webpage's title) from the internet and storing it locally without any manual effort.

---

## 🛠️ Key Concepts Used

- `requests` — for fetching webpage content
- `re` (Regular Expressions) — for extracting the `<title>` tag
- Exception Handling (`try-except`)
- File Handling (writing to `.txt` files)
- Function-based program structure

---

## 📂 Project Structure

```
webpage-title-scraper/
│
├── Code_Alpha_AUTOMATION_WITH_PYTHON_SCRIPTS.ipynb   # Main notebook
├── webpage_title.txt                                 # Output file (auto-generated)
└── README.md                                         # Project documentation
```

---

## 🚀 How to Run

1. **Clone or download** this project to your local machine.
2. **Install the required library** (if not already installed):
   ```bash
   pip install requests
   ```
3. **Open the notebook** in Jupyter Notebook, Google Colab, or VS Code.
4. **Run all cells** in order.
5. The script will fetch the fixed webpage, extract its title, and save it into `webpage_title.txt`.

> 💡 You can change the target website by editing the `url` variable inside the `main()` function.

---

## 🖥️ Sample Output

```
====================================
      WEBPAGE TITLE SCRAPER
====================================

Fetching webpage: https://Smalltextgenerator.it.com ...
Page Title Found: Small Text Generator – Transform Your Text: Tiny, Bold, and Unique Styles Instantly

✅ Title successfully saved to 'webpage_title.txt'
```

**Generated `webpage_title.txt` file contents:**
```
Website URL: https://Smalltextgenerator.it.com
Page Title: Small Text Generator – Transform Your Text: Tiny, Bold, and Unique Styles Instantly
```

---

## 📋 Requirements

- Python 3.x
- `requests` library

Install via:
```bash
pip install requests
```

---

## 🙋‍♀️ Author

**Sajida Shaheen**
Python Programming Intern — Code Alpha
Batch: 1st August – 30th August

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
