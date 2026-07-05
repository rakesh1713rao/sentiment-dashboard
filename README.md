# 📊 Sentiment Analysis Dashboard

Analyze the sentiment of Reddit posts (or any text) and visualize the results in a beautiful interactive dashboard — powered by **VADER** (no API key, works offline) and **Plotly**.

---

## 🖥️ Dashboard Preview

```
┌────────────────────────────────────────────────────────┐
│  📊 Sentiment Analysis Dashboard                       │
│                                                        │
│  📝 Total   😊 Positive   😐 Neutral   😞 Negative    │
│     20          9 (45%)      6 (30%)      5 (25%)      │
│                                                        │
│  [Pie Chart]          [Bar Chart by Source]            │
│                                                        │
│  [Compound Score Histogram]                            │
│                                                        │
│  Title                  Sentiment   Score   Source     │
│  Python 3.13 released…  😊 positive  0.82  r/python   │
│  Stock market crashes…  😞 negative -0.71  r/worldnews│
└────────────────────────────────────────────────────────┘
```

---

## ✨ Features

- 🧠 **VADER sentiment analysis** — offline, no API key needed
- 📦 **Built-in sample data** — run the dashboard instantly with zero setup
- 🔴 **Reddit API** — fetch live posts from any subreddit
- 📁 **CSV upload** — analyze any text dataset
- 📊 Pie chart, grouped bar chart, histogram — all interactive
- 🔍 Filter by sentiment type and Reddit score
- ⬇️ Download results as CSV
- 🧪 11 unit tests included

---

## 📁 Project Structure

```
day4-sentiment-dashboard/
├── app/
│   ├── analyzer.py         # VADER + Transformers sentiment engine
│   ├── dashboard.py        # Streamlit dashboard
│   └── fetcher.py          # Reddit API + CSV + sample data loader
├── config/
│   ├── __init__.py
│   └── settings.py         # API credentials, colors, defaults
├── data/                   # Drop your CSV files here
├── tests/
│   └── test_sentiment.py   # 11 unit tests
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/day4-sentiment-dashboard.git
cd day4-sentiment-dashboard
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the dashboard

```bash
streamlit run app/dashboard.py
```

Opens at `http://localhost:8501` — uses **sample data instantly**, no setup needed!

---

## 🔴 Optional: Reddit API Setup (for live data)

1. Go to 👉 **https://www.reddit.com/prefs/apps**
2. Click **"Create App"** → choose **script**
3. Copy your `client_id` and `client_secret`
4. Paste them in `config/settings.py`:

```python
REDDIT_CLIENT_ID     = "your_client_id"
REDDIT_CLIENT_SECRET = "your_client_secret"
```

---

## 📁 Analyze Your Own CSV

Your CSV just needs a `title` column:

```csv
title,source
"I love this new product!",custom
"Worst experience ever",custom
"The package arrived today",custom
```

Upload it via the **"Upload CSV"** option in the sidebar.

---

## 🧠 How VADER Works

VADER (Valence Aware Dictionary and sEntiment Reasoner) gives each text a **compound score** between -1 and +1:

| Compound Score | Label       |
| -------------- | ----------- |
| ≥ 0.05         | 😊 Positive |
| -0.05 to 0.05  | 😐 Neutral  |
| ≤ -0.05        | 😞 Negative |

No model download needed — it uses a hand-crafted lexicon tuned for social media text.

---

## 🤖 Optional: Use Transformers (More Accurate)

Uncomment in `requirements.txt`:

```
transformers>=4.38.0
torch>=2.0.0
```

Then in `config/settings.py`:

```python
SENTIMENT_MODEL = "transformers"
```

First run downloads ~268MB DistilBERT model automatically.

---

## 🧪 Run Tests

```bash
pytest tests/ -v
```

11 tests covering: positive/negative/neutral detection, batch analysis, empty string handling, sample data loading.

---

## 🐛 Common Errors & Fixes

| Error                                          | Fix                                                         |
| ---------------------------------------------- | ----------------------------------------------------------- |
| `ModuleNotFoundError: vaderSentiment`          | Run `pip install -r requirements.txt`                       |
| Reddit `prawcore.exceptions.ResponseException` | Check credentials in `config/settings.py`                   |
| `No module named 'config'`                     | Run from the project root: `streamlit run app/dashboard.py` |

---

## 💡 What I Learned

- How VADER sentiment scoring works (compound, pos, neg, neu)
- How to fetch data from Reddit using the PRAW library
- How to build interactive charts with Plotly Express
- How to structure a multi-tab Streamlit dashboard
- How to handle multiple data sources in one app

---

## 📄 License

MIT License — free to use, modify, and build on!
