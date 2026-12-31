# ✉️ Cold Email Generation Tool

A Streamlit tool that turns a job posting URL into a personalised cold email. It scrapes the job description, finds the most relevant projects from your portfolio in a vector database, and asks an LLM to write the email.

## Features
- Web scraping: extracts job details from a posting URL
- Portfolio matching: finds the most relevant projects from a CSV (ChromaDB vector search)
- LLM email generation: writes a tailored email that links the matching projects

## Tech stack
Python, Streamlit, LangChain, Groq, ChromaDB, BeautifulSoup, Pandas

## Project structure
```
main.py          # Streamlit app
chains.py        # LLM prompts and chains
portfolio.py     # Loads the portfolio CSV and queries ChromaDB
resources/
  my_portfolio.csv   # Your skills and project links
requirements.txt
```

## Run locally
```
git clone https://github.com/ishan-kapoor/Cold-Email-Generation-Tool.git
cd Cold-Email-Generation-Tool
pip install -r requirements.txt
```
Create a `.env` file:
```
GROQ_API_KEY=your_key_here
```
Edit `resources/my_portfolio.csv` with two columns: `Techstack` and `Links`. Then run:
```
streamlit run main.py
```

## How it works
1. Paste the URL of a job posting.
2. The tool scrapes and cleans the job description.
3. The skills the job needs are matched against your portfolio in ChromaDB.
4. The LLM writes an email that includes your best-matching links.

## Roadmap
Support for more vector databases, better matching, and templates for different roles.

## Author
Ishan Kapoor: [GitHub](https://github.com/ishan-kapoor) | [LinkedIn](https://linkedin.com/in/ishankpr)
