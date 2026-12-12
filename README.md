<div align="center">

# 🧠 MindFree

### *Free your mind, one breath at a time.*

**An AI-powered mental wellness assistant that detects stress and emotion from text and recommends personalised relaxation techniques.**

![React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white)
![PyTorch](https://img.shields.io/badge/DL-PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Models-Hugging%20Face-FFD21E?logo=huggingface&logoColor=black)

[Live Demo](#) · [Research Paper](#) · [Report a Bug](https://github.com/DjAhnaf17/mindfree/issues)

</div>

---

## 📌 Table of Contents
- [About the Project](#-about-the-project)
- [Problem Statement](#-problem-statement)
- [Objectives](#-objectives)
- [Research Questions](#-research-questions)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Datasets](#-datasets)
- [Methodology](#-methodology)
- [Evaluation Metrics](#-evaluation-metrics)
- [Results](#-results)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Ethical Considerations](#-ethical-considerations)
- [Limitations & Future Work](#-limitations--future-work)
- [Citation](#-citation)
- [Disclaimer](#%EF%B8%8F-disclaimer)

---

## 💡 About the Project

**MindFree** is a deep-learning-based mental wellness web application. A user describes how they feel in natural language; MindFree analyses the text with fine-tuned transformer models to detect **stress level** and **emotional state**, then recommends an evidence-informed coping technique — such as guided breathing, grounding exercises, or calming sounds — matched to that state.

Unlike generic wellness apps that offer the same exercise to everyone, MindFree **adapts its suggestions** based on the detected emotion and on user feedback about what has helped before.

---

## ❗ Problem Statement

Stress and anxiety are rising sharply among students and young professionals, driven by academic pressure, competitive exams, and work deadlines. Yet:

- Most people **do not recognise stress early** or know which coping technique to use in the moment.
- Professional mental-health support is **limited, expensive, or stigmatised**, especially in India.
- Existing wellness apps are largely **static** — they do not understand what the user is actually feeling.

There is a need for an **accessible, private, and intelligent first-line support tool** that understands a user's emotional state and guides them toward immediate relief, while directing them to professional help when needed.

---

## 🎯 Objectives

1. **Detect stress** from user-written text using a fine-tuned transformer model (binary: stressed / not stressed, mapped to Low / Medium / High using prediction confidence).
2. **Classify emotion** (sadness, joy, love, anger, fear, surprise) to understand the *type* of distress.
3. **Recommend personalised coping interventions** by combining detected stress and emotion through a rule-based recommendation engine.
4. **Personalise over time** by prioritising techniques the user has rated as helpful.
5. **Track mood history** to help users recognise patterns and triggers.
6. **Ensure user safety** by detecting crisis language and immediately surfacing professional helplines.
7. **Compare deep learning architectures** (LSTM, DistilBERT, RoBERTa) for stress detection to identify the best accuracy–efficiency trade-off for a real-time web application.

---

## 🔬 Research Questions

- **RQ1:** How do recurrent (Bi-LSTM) and transformer-based models (DistilBERT, RoBERTa) compare in detecting stress from social-media-style text?
- **RQ2:** Does combining stress detection with emotion classification produce more relevant coping recommendations than stress detection alone?
- **RQ3:** Do users report a reduction in self-rated stress after using a MindFree-recommended intervention? *(small-scale pilot study)*

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 💬 **AI Chat** | Users describe their feelings; the model detects stress level and emotion in real time |
| 🌬️ **Guided Breathing** | Animated breathing circle (Box breathing, 4-7-8) |
| 🧘 **Grounding Exercise** | Interactive 5-4-3-2-1 sensory grounding cards |
| 🎵 **Calming Sounds** | Rain, ocean, and forest ambience |
| ⏱️ **Study Timer** | Pomodoro timer for exam and work stress |
| 📊 **Mood History** | Weekly stress chart and colour-coded mood calendar |
| 👍 **Personalisation** | Remembers which techniques helped and suggests them first |
| 📈 **Before/After Rating** | Users rate stress (1–10) before and after an exercise |
| 🥗 **Healthy Habits** | Mood-friendly food, sleep, and hydration tips |
| 🆘 **Safety Net** | Crisis-language detection with instant helpline access |

---

## 🏗️ System Architecture

```
┌──────────────────────────────┐
│      React Frontend          │
│  Chat · Relax · Mood · Help  │
└──────────────┬───────────────┘
               │  REST API (Axios)
┌──────────────▼───────────────┐
│       FastAPI Backend        │
│  ┌────────────────────────┐  │
│  │  Safety Check (crisis) │  │
│  └───────────┬────────────┘  │
│  ┌───────────▼────────────┐  │
│  │ Stress Model (BERT)    │  │
│  │ Emotion Model (BERT)   │  │
│  └───────────┬────────────┘  │
│  ┌───────────▼────────────┐  │
│  │ Recommendation Engine  │  │
│  │ (rules + user feedback)│  │
│  └───────────┬────────────┘  │
└──────────────┼───────────────┘
               │
┌──────────────▼───────────────┐
│   SQLite (mood history,      │
│   feedback, check-ins)       │
└──────────────────────────────┘
```

**Flow:** User message → safety check → stress + emotion prediction → recommendation engine → personalised suggestion → user feedback stored → future suggestions improved.

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| **React 18 + Vite** | UI framework and build tool |
| **Tailwind CSS** | Styling |
| **Framer Motion** | Breathing and transition animations |
| **Recharts** | Mood history charts |
| **React Router** | Page navigation |
| **Axios** | API communication |
| **Lucide React** | Icons |
| **Web Speech API** | Optional voice input |

### Backend
| Technology | Purpose |
|---|---|
| **FastAPI** | REST API server |
| **Uvicorn** | ASGI server |
| **SQLite + SQLAlchemy** | Data storage |
| **Pydantic** | Request validation |

### Machine Learning / Deep Learning
| Technology | Purpose |
|---|---|
| **PyTorch** | Deep learning framework |
| **Hugging Face Transformers** | DistilBERT / RoBERTa fine-tuning |
| **Hugging Face Datasets** | Dataset loading |
| **scikit-learn** | Metrics and evaluation |
| **Pandas / NumPy** | Data processing |
| **Matplotlib / Seaborn** | Result visualisation |
| **Google Colab (GPU)** | Model training |

### Deployment
| Technology | Purpose |
|---|---|
| **Vercel** | Frontend hosting |
| **Hugging Face Spaces / Render** | Backend + model hosting |
| **GitHub** | Version control |

---

## 📚 Datasets

| Dataset | Task | Size | Source |
|---|---|---|---|
| **Dreaddit** | Stress detection (binary) | ~3.5k labelled Reddit posts | Turcan & McKeown, 2019 |
| **dair-ai/emotion** | Emotion classification (6 classes) | ~20k English text samples | Saravia et al., 2018 |

Both datasets are publicly available for research use. No personally identifiable information is used.

---

## 🧪 Methodology

1. **Data Preprocessing** — lowercasing, removal of URLs and special characters, tokenisation with model-specific tokenisers, train/validation/test split.
2. **Baseline Model** — Bi-LSTM with GloVe embeddings.
3. **Transformer Models** — fine-tune **DistilBERT** and **RoBERTa** for stress detection; fine-tune **DistilBERT** for emotion classification.
4. **Model Comparison** — evaluate all models on the same held-out test set (RQ1).
5. **Recommendation Engine** — map *(stress level, emotion)* pairs to coping techniques grounded in established practices (breathing, grounding, behavioural activation); re-rank using user feedback.
6. **Safety Layer** — keyword and model-based crisis detection with helpline escalation.
7. **Pilot User Study** — participants rate stress (1–10) before and after a recommended intervention, and rate recommendation relevance (RQ2, RQ3). Informed consent is obtained from all participants.

---

## 📏 Evaluation Metrics

| Component | Metrics |
|---|---|
| Stress detection | Accuracy, Precision, Recall, **F1-score**, ROC-AUC |
| Emotion classification | Accuracy, Macro-F1, Confusion Matrix |
| Efficiency | Inference time (ms), model size (MB) |
| User study | Mean stress reduction (before vs. after), recommendation relevance (1–5 Likert), System Usability Scale (SUS) |

---

## 📊 Results

> *To be updated after experiments.*

| Model | Accuracy | Precision | Recall | F1-score | Inference (ms) |
|---|---|---|---|---|---|
| Bi-LSTM (baseline) | – | – | – | – | – |
| DistilBERT | – | – | – | – | – |
| RoBERTa | – | – | – | – | – |

| Pilot Study | Value |
|---|---|
| Participants | – |
| Avg. stress before (1–10) | – |
| Avg. stress after (1–10) | – |
| Avg. relevance rating (1–5) | – |
| SUS score | – |

---

## 📁 Project Structure

```
mindfree/
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Chat.jsx
│   │   │   ├── Relax.jsx
│   │   │   ├── MoodHistory.jsx
│   │   │   ├── HealthyHabits.jsx
│   │   │   └── Help.jsx
│   │   ├── components/
│   │   │   ├── BreathingCircle.jsx
│   │   │   ├── GroundingCards.jsx
│   │   │   ├── MoodChart.jsx
│   │   │   ├── StressMeter.jsx
│   │   │   └── SuggestionCard.jsx
│   │   ├── services/api.js
│   │   └── App.jsx
│   └── package.json
│
├── backend/
│   ├── main.py              # FastAPI routes
│   ├── models.py            # Model loading & inference
│   ├── recommender.py       # Recommendation engine
│   ├── safety.py            # Crisis detection
│   ├── database.py          # SQLite setup
│   └── requirements.txt
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_lstm_baseline.ipynb
│   ├── 03_transformer_training.ipynb
│   └── 04_evaluation.ipynb
│
├── paper/                   # Research paper (LaTeX / PDF)
├── docs/                    # Screenshots & diagrams
└── README.md
```

---

## ⚙️ Installation

### Prerequisites
- Node.js 18+
- Python 3.10+
- Git

### 1. Clone the repository
```bash
git clone https://github.com/DjAhnaf17/mindfree.git
cd mindfree
```

### 2. Backend setup
```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```
Backend runs at `http://localhost:8000` · API docs at `http://localhost:8000/docs`

### 3. Frontend setup
```bash
cd frontend
npm install
npm run dev
```
Frontend runs at `http://localhost:5173`

---

## 🚀 Usage

1. Open the app and go to **Chat**.
2. Describe how you feel, e.g. *"I have exams tomorrow and I can't focus, I feel really nervous."*
3. MindFree shows your **stress level** and **emotion**, and suggests a technique.
4. Try the exercise, then rate whether it helped 👍 / 👎.
5. Check **Mood History** to see your patterns over time.

### Example API request
```bash
curl -X POST http://localhost:8000/analyze \
  -H "Content-Type: application/json" \
  -d '{"text": "I have exams tomorrow and I feel very nervous"}'
```
```json
{
  "stress": "High",
  "emotion": "fear",
  "confidence": 0.91,
  "suggestion": "Box Breathing",
  "message": "Let's take a slow breath together."
}
```

---

## 🛡️ Ethical Considerations

- **Not a diagnostic tool:** MindFree provides wellness support only and does not diagnose or treat any mental health condition.
- **Safety first:** crisis-related language triggers an immediate display of professional helplines.
- **Privacy:** user data is stored locally; no data is shared with third parties.
- **Informed consent:** all pilot study participants provide written consent and may withdraw at any time.
- **Bias awareness:** training data is English-language Reddit text and may not represent all cultures, age groups, or linguistic styles (e.g. Hinglish).

---

## 🔭 Limitations & Future Work

**Limitations**
- Text-only input; does not use voice tone or physiological signals.
- Training data is English and Western-centric.
- Pilot study is small-scale.

**Future Work**
- Hindi / Hinglish support using multilingual models (MuRIL, XLM-R).
- Voice-based emotion detection.
- Wearable integration (heart rate, HRV) for passive stress detection.
- Reinforcement-learning-based personalisation.
- Larger, longitudinal user study.

---

## 📖 Citation

If you use this work, please cite:

```bibtex
@misc{mindfree2026,
  title  = {MindFree: A Transformer-Based Stress and Emotion Detection System for Personalised Mental Wellness Recommendations},
  author = {Jawwad Ahnaf and <Co-author / Guide Name>},
  year   = {2026},
  note   = {GitHub repository},
  url    = {https://github.com/DjAhnaf17/mindfree}
}
```

### References
1. Turcan, E., & McKeown, K. (2019). *Dreaddit: A Reddit Dataset for Stress Analysis in Social Media.* Proceedings of the 10th International Workshop on Health Text Mining and Information Analysis (LOUHI).
2. Saravia, E., Liu, H.-C. T., Huang, Y.-H., Wu, J., & Chen, Y.-S. (2018). *CARER: Contextualized Affect Representations for Emotion Recognition.* Proceedings of EMNLP.
3. Sanh, V., Debut, L., Chaumond, J., & Wolf, T. (2019). *DistilBERT, a distilled version of BERT: smaller, faster, cheaper and lighter.* arXiv:1910.01108.
4. Liu, Y., et al. (2019). *RoBERTa: A Robustly Optimized BERT Pretraining Approach.* arXiv:1907.11692.

---

## ⚠️ Disclaimer

MindFree is a research prototype intended for **wellness support and educational purposes only**. It is **not** a substitute for professional medical advice, diagnosis, or treatment.

**If you are in distress or having thoughts of self-harm, please reach out immediately:**
- 🇮🇳 **Tele-MANAS:** 14416 or 1-800-891-4416 (24×7, free)
- 🇮🇳 **KIRAN Mental Health Helpline:** 1800-599-0019
- 🚑 **Emergency:** 112

---

## 👤 Author

**Jawwad Ahnaf**
Data Science, Loyola College

📧 [jawwadahnaf04@gmail.com](mailto:jawwadahnaf04@gmail.com) · 🔗 [LinkedIn](https://www.linkedin.com/in/jawwad-ahnaf-998727387/) · 🐙 [GitHub](https://github.com/DjAhnaf17)
