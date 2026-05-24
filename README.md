# 🎁 The Gift Shop — AI-Powered Gift Recommendation Engine

> *"Because thoughtful gifting shouldn't be guesswork."*

**Built by Gaurab & Vidushi | Final AI Project — Prof. Armen Pisdotchian**

---

## 📌 Project Overview

**The Gift Shop** is an AI-powered gift recommendation engine that combines a structured interview with free-text human context to generate personalized, budget-aware gift ideas — and explains *why* each gift makes sense.

Instead of generic lists, the app uses **Llama 3.1 via Groq** as a reasoning engine that weighs the recipient's persona, occasion, budget, and unique personal context to surface 3–5 thoughtful recommendations with shopping links.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🎯 **28 Occasions** | Holidays, milestones, cultural events, and professional occasions |
| 💰 **Budget Enforcement** | AI strictly respects your budget range — no $500 suggestions on a $25 budget |
| 🧠 **Explainable AI** | Every recommendation comes with a *Logic Rationale* (not a black box) |
| 🛒 **Gift Cart** | Save favorites, add notes, and shop directly on Amazon |
| 🖼️ **Dynamic Hero Images** | Occasion-specific visuals update in real time |
| 💬 **Free-Text Context** | Describe the person naturally — the AI handles the rest |

---

## 🏗️ Architecture

```
User Input (Gradio UI)
        │
        ▼
┌─────────────────────────┐
│  Interview Layer        │  Occasion + Budget + Persona + Goal
│  + Free-Text Context    │  "He works in a camper van, loves climbing..."
└──────────┬──────────────┘
           │
           ▼
┌─────────────────────────┐
│  Groq API               │  llama-3.1-8b-instant
│  (AI Reasoning Engine)  │  Low temperature (0.3) for logical consistency
└──────────┬──────────────┘
           │
           ▼
┌─────────────────────────┐
│  Markdown Table Output  │  Gift | Rationale | Price | Amazon Link
│  → Rendered as HTML     │
└──────────┬──────────────┘
           │
           ▼
┌─────────────────────────┐
│  Gift Cart              │  Save, annotate, and shop
└─────────────────────────┘
```

---

## 🚀 Quick Start

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/gift-shop-ai.git
cd gift-shop-ai
```

### 2. Install dependencies
```bash
pip install openai gradio markdown
```

### 3. Set up your API key
```bash
cp .env.example .env
# Edit .env and add your Groq API key
```

Get a free Groq API key at [console.groq.com](https://console.groq.com) — it's free and fast.

### 4. Run the notebook
Open `gift_shop_app.ipynb` in Jupyter or Google Colab and run all cells.

> ⚠️ **Important:** Never paste your real API key directly into the notebook. Load it from your `.env` file or as an environment variable.

---

## 📁 File Structure

```
gift-shop-ai/
├── gift_shop_app.ipynb        # Full Gradio app (main deliverable)
├── gift_shop_prototype.ipynb  # Early prototype & reasoning engine exploration
├── .env.example               # Template — copy to .env and fill in your key
├── .gitignore                 # Keeps secrets and clutter out of git
└── README.md                  # You are here
```

---

## 🔧 Tech Stack

| Tool | Role |
|---|---|
| **Llama 3.1 (8B Instant)** | Core AI reasoning model |
| **Groq API** | Ultra-fast LLM inference |
| **Gradio** | Web UI framework |
| **Python `markdown`** | Renders AI table output as HTML |
| **Amazon Search URLs** | Direct shopping integration |

---

## 💡 Business Insights & Leadership Takeaways

This project demonstrates three high-value AI product principles:

1. **Explainability builds trust.** Every AI recommendation includes a plain-language rationale. Users are far more likely to act on a gift suggestion when they understand *why* it was chosen.

2. **Constraint-first prompting improves output quality.** By enforcing the budget constraint explicitly in the system prompt (not just as a preference), the AI produces consistently on-target results rather than aspirational but irrelevant suggestions.

3. **Human context beats structured forms alone.** The free-text "describe them" field — messy, unstructured, human — produces better recommendations than any dropdown ever could. This reflects a broader truth: real-world data is messy, and AI systems that embrace that outperform those that try to sanitize it first.

---

## ⚠️ API Key Security

**Never commit your real API key to GitHub.** This repo uses a placeholder (`YOUR_GROQ_API_KEY_HERE`) in all notebooks. Always:
- Store keys in `.env` (which is git-ignored)
- Load with `os.environ.get("GROQ_API_KEY")`
- Rotate your key immediately if it's ever accidentally pushed

---

## 👥 Authors

- **Gaurab** — AI logic engine, prompt engineering, cart functionality
- **Vidushi** — UI design, occasion system, Gradio integration

*Final Project | AI Course | Prof. Armen Pisdotchian*
