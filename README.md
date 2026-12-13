# 🩺 Diabetic Diet Advisory System

**An AI + Machine Learning nutrition assistant built with Python and Streamlit.**

Users create an account, save a health profile, and enter any food or meal. The app combines a machine-learning baseline with a generative-AI assessment to give a short, context-aware dietary insight, and can export it as a PDF report.

🔗 **Live demo:** https://diabetic-diet-advisory-system-sgxkjqdyg3y43s8isysbpy.streamlit.app/

> ⚠️ **Educational project only.** This app does not diagnose, treat, cure or prevent any medical condition and is not a substitute for advice from a qualified healthcare professional.

---

## 📸 Screenshots

**Create an account and set up a health profile**

![Create account](screenshots/01-create-account.png)
![Health and diet information](screenshots/02-health-and-diet-form.png)

**Analyze a meal: baseline ML signal**

![Analyze meal](screenshots/03-analyze-meal.png)

**Context-aware AI assessment (takes the user's profile and intolerances into account)**

![AI assessment](screenshots/04-ai-assessment.png)

**Meal history saved per user**

![Meal history](screenshots/05-meal-history.png)

---

## ✨ Features

- **Account system:** sign up and sign in with salted PBKDF2-SHA256 password hashing (200,000 iterations).
- **Patient profile:** age, diabetes status, glucose, BMI, blood pressure, dietary preference, allergies and activity level; editable at any time.
- **Baseline ML model:** a Logistic Regression classifier (trained on the Pima Indians Diabetes dataset) produces a risk signal and probability from the user's health measurements.
- **Generative-AI assessment:** Google Gemini reviews the food or meal using the user's profile and a set of dietary guidelines (carbohydrate quality, fibre, protein, portion size, added sugar, allergies, etc.), with automatic fallback across several Gemini models if one is unavailable.
- **Meal history:** every analysis is saved per user in SQLite and shown in a history tab.
- **PDF report:** download a personalised report of the assessment.
- **Custom UI:** themed Streamlit dashboard with sign-in, analysis, history and profile tabs.

## 🧠 How it works

```
Health profile ──► Scaler + Logistic Regression ──► baseline risk signal + probability
                                                          │
Food / meal text ─────────────────────────────────────────┤
Dietary guidelines + profile + allergies ─────────────────┤
                                                          ▼
                                            Gemini (with model fallback)
                                                          │
                                                          ▼
                              Context-aware assessment ► saved to history ► PDF report
```

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| App / UI | Streamlit, custom CSS |
| Machine learning | scikit-learn (Logistic Regression, SVM, Random Forest, scaler), NumPy |
| Generative AI | Google Gemini API (`google-genai`) |
| Database | SQLite |
| Security | PBKDF2-SHA256 salted hashing, `hmac.compare_digest`, HTML escaping of user input |
| Reports | fpdf |

## 📁 Project structure

```
diabetic-diet-advisory-system/
├── app.py                    # Streamlit app (UI, auth, database, ML + AI logic, PDF)
├── best_model.pkl            # Trained classifier (Logistic Regression)
├── scaler.pkl                # Feature scaler used with the model
├── notebooks/
│   └── miniproject.ipynb     # Model training and comparison (Google Colab)
├── screenshots/              # Images used in this README
├── requirements.txt          # Python dependencies
├── .gitignore
├── .devcontainer/            # Dev container configuration
└── README.md
```

## 🚀 Getting started

**1. Clone the repository**

```bash
git clone https://github.com/anushkapatil-dev/diabetic-diet-advisory-system.git
cd diabetic-diet-advisory-system
```

**2. Create a virtual environment and install dependencies**

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

**3. Add your Gemini API key**

Get a free key from [Google AI Studio](https://aistudio.google.com/), then create the file `.streamlit/secrets.toml`:

```toml
GEMINI_API_KEY = "your-api-key-here"
```

> Never commit this file. It is listed in `.gitignore`.

**4. Run the app**

```bash
streamlit run app.py
```

The app creates its SQLite database (`patient_history.db`) automatically on first run.

## 📊 Model details

- **Dataset:** Pima Indians Diabetes dataset (768 records, 8 features).
- **Evaluation:** held-out test set of 154 records (99 non-diabetic, 55 diabetic).
- **Models compared:** Logistic Regression, SVM and Random Forest. Logistic Regression scored highest and is the one used in the app.
- **Inputs used by the app:** glucose, blood pressure, BMI and age come from the user's profile. The remaining dataset features (pregnancies, skin thickness, insulin, diabetes pedigree function) are not collected and are set to fixed default values.

| Model | Accuracy | Precision (diabetic) | Recall (diabetic) | F1 (diabetic) |
|---|---|---|---|---|
| **Logistic Regression** ✅ | **0.753** | 0.65 | 0.67 | 0.66 |
| SVM | 0.734 | 0.65 | 0.56 | 0.60 |
| Random Forest | 0.721 | 0.61 | 0.62 | 0.61 |

Full training and evaluation code is in [`notebooks/miniproject.ipynb`](notebooks/miniproject.ipynb).

## ⚠️ Limitations

Being upfront about what this project does and does not do:

- **The ML output is a risk signal about the user's health measurements, not a verdict on a food.** It is the same for every food for a given profile. The Gemini step is what adds food-specific context, and the prompt explicitly tells it not to treat the baseline as a judgement about the food.
- **Moderate model performance.** Logistic Regression reaches about 75% accuracy, and it catches roughly two out of three diabetic cases in the test set (recall 0.67), so it would miss about one in three. That is not good enough for any real medical use.
- **Small, narrow dataset.** The Pima dataset is small and covers a specific population, so the model should not be expected to generalise.
- **Simplified inputs.** Some model features use default values, and the dataset's blood-pressure feature is diastolic while the app asks for systolic pressure. Aligning these is on the improvement list below.
- **LLM output can be wrong.** AI-generated dietary advice should always be checked with a professional.
- **Not built for real patient data.** Data is stored in a local SQLite file, which is not persistent or secure enough for real medical records, especially on free hosting.

## 🔮 Future improvements

- Train on a larger, more representative dataset that matches the inputs the app actually collects
- Use cross-validation and hyperparameter tuning, handle class imbalance, and choose the model by recall/F1 instead of accuracy alone
- Add a confusion matrix and ROC curve to the evaluation
- Add a nutrition database (e.g. glycaemic index values) to ground the AI's answers in real food data
- Move storage to a persistent hosted database
- Add automated tests and a CI workflow

## 📚 What I learned

### Machine learning

- **Logistic Regression:** it is a classification model that outputs a probability between 0 and 1, which is what the app shows as the "model probability". It is simple, fast and easy to explain, and it performed best on this dataset.
- **SVM and Random Forest:** I trained both to compare against Logistic Regression. An SVM looks for the boundary that separates the two classes with the widest margin, and a Random Forest averages many decision trees. The more complex model did not automatically win: on this small dataset Logistic Regression (75.3%) beat SVM (73.4%) and Random Forest (72.1%).
- **Train/test split and scaling:** I held out part of the data to test on, and scaled the features. The scaler is saved alongside the model so the app transforms new user input in exactly the same way.
- **Accuracy is not enough:** about 64% of the test set is non-diabetic, so a model that always answered "not diabetic" would already score about 64%. That is why I also looked at precision, recall and F1.
- **Precision, recall and F1:** precision is how many of the people the model flags as diabetic really are; recall is how many of the truly diabetic people it catches; F1 balances the two. For a health problem, recall matters a lot, because a missed case is worse than a false alarm. Our model's recall for the diabetic class is 0.67, which shows there is plenty of room to improve.
- **Choosing a model:** I picked the best model by accuracy, but I now know that recall and F1 for the diabetic class would be a better way to decide for a health use case.

### Building the app

- **Using an LLM API:** how to call the Gemini API, write a prompt that includes the user's profile and dietary guidelines, limit the response (length, no diagnosis, no medication advice), and keep the app working by falling back to other models when one fails.
- **Password security:** why passwords must never be stored as plain text, and how salting and PBKDF2 hashing work, with a constant-time comparison when checking them.
- **Saving a trained model:** using `pickle` to save and load the model and scaler so the app doesn't retrain.
- **Streamlit:** building a multi-tab app with forms, session state, secrets management and custom styling.
- **SQLite:** storing per-user accounts, profiles and meal history.
- **Safe handling of input and secrets:** escaping user text before showing it as HTML and keeping API keys out of the repository.
- **Presenting a project honestly:** writing down limitations clearly instead of overselling the results.

### What I would do differently next time

- **Train the model properly on a better dataset.** The Pima dataset has only 768 records from one population, and it doesn't match what the app asks users for. Next time I would look for a larger, more representative dataset (for example, large public health-survey data), choose the input features first so the app and the model match, and then train on it.
- **Evaluate more carefully:** use cross-validation and hyperparameter tuning, deal with the class imbalance, and pick the model using recall and F1 together with a confusion matrix, not only accuracy.
- **Make the ML part actually depend on the food.** Right now the baseline result only depends on the user's profile. A better design would use real nutrition data (carbohydrates, fibre, glycaemic index) in the model or alongside it.

## 👥 Team

Built as an AIML Mini Project by:

- **Anushka Patil**
- **Aditya Palan**
- **Siddhesh Navle**

## 📄 Disclaimer

This application is an educational AI/ML project. It does not diagnose, treat, cure or prevent diabetes and should not replace advice from a qualified healthcare professional.
