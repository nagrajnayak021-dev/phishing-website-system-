# 🛡️ Phishing Website Detection System

A machine learning system that classifies a website URL as **phishing (bad)** or **legitimate (good)** using only the text of the URL: no page download and no third-party lookups. A Logistic Regression model trained on about 550K labelled URLs reaches **~96.5% test accuracy**. It is served through a simple **Flask** web app where you paste a URL and get an instant verdict.

---

## 📌 Problem Statement

Phishing sites copy trusted brands (PayPal, banks, Skype, Amazon…) to steal credentials. Their URLs often give them away: brand names buried deep in the path, `login`/`verification`/`cgi-bin` fragments, random hex strings, `.php` endpoints on unrelated domains. This project learns those patterns straight from the URL string, so a link can be screened **before** anyone opens it.

---

## 📊 Dataset

| Property | Value |
|---|---|
| File | `phishing_site_urls.csv.gz` (compressed CSV) |
| Rows | 549,346 URLs |
| Columns | `URL`, `Label` |
| Classes | `good` – 392,924 (71.5%) · `bad` – 156,422 (28.5%) |
| Missing values | None |

Sample rows:

```
URL                                                                     Label
nobell.it/70ffb52d.../login.SkyPe.com/en/cgi-bin/verification/login/... bad
www.dghjdgf.com/paypal.co.uk/cycgi-bin/webscrcmd=_home-customer&...     bad
youtube.com/watch?v=qI0TQJI3vdU                                         good
```

---

## ⚙️ Approach

### 1. Text preprocessing (NLP on URLs)
- **Tokenization**: `nltk.RegexpTokenizer(r'[A-Za-z]+')` splits each URL into alphabetic tokens (e.g. `nobell`, `login`, `SkyPe`, `verification`, `php`)
- **Stemming**: `SnowballStemmer('english')` reduces tokens to their root forms
- Tokens are joined back into a single "document" per URL

### 2. Exploratory analysis
- **Word clouds** for good vs. bad URLs show the vocabulary that sets them apart (phishing URLs are full of `login`, `secure`, `account`, `paypal`, `cgi`, `bin`, `php`, …)

### 3. Feature engineering
- **Bag-of-Words** with `CountVectorizer`, which turns every URL into a sparse token-count vector

### 4. Modelling
80/20 train–test split on the full dataset:

| Model | Train Acc. | Test Acc. |
|---|---|---|
| **Logistic Regression** *(deployed)* | 97.98% | **96.54%** |
| Multinomial Naive Bayes | – | 95.80% |

Both models correctly classified a hand-picked set of unseen phishing and legitimate URLs.

### 5. Experimental: embeddings & transformers (`word2vec.ipynb`)
- **Word2Vec** (gensim, 100-dim): URL tokens are embedded and each URL is represented by its averaged token vector
- **RoBERTa fine-tuning** (Hugging Face `roberta-base`, 4 epochs) for sequence classification on the raw URL text
- This notebook is a work in progress. Its results are not part of the deployed app yet.

---

## 🖥️ Web Application

`app.py` is a Flask app that:
1. Takes a URL from the form on `templates/index.html`
2. Strips the `http(s)://` and `www.` prefixes
3. Vectorizes it with the saved `CountVectorizer` and predicts with the saved Logistic Regression model
4. Shows **"This is a Phishing website !!"** or **"This is healthy and good website !!"**

---

## 📁 Project Structure

```
phishing-website-system-/
├── app.py                                  # Flask web app (inference)
├── templates/
│   └── index.html                          # UI (Tailwind + Bootstrap)
├── Phishing website detection system.ipynb # EDA, preprocessing, BoW, LR & NB training
├── word2vec.ipynb                          # Word2Vec + RoBERTa experiments
├── phishing.pkl                            # Trained Logistic Regression model (used by app)
├── phishing_mnb.pkl                        # Trained Multinomial Naive Bayes model
├── vectorizer.pkl                          # Fitted CountVectorizer
├── phishing_site_urls.csv.gz               # Dataset (compressed)
├── requirements.txt
└── LICENSE
```

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/nagrajnayak021-dev/phishing-website-system-.git
cd phishing-website-system-
```

### 2. Create a virtual environment & install dependencies
```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install flask scikit-learn==1.1.2 pandas numpy
```
> The saved models were pickled with **scikit-learn 1.1.2**. Using the same version avoids unpickling warnings or errors.

To re-run the notebooks you'll also need:
```bash
pip install nltk matplotlib seaborn wordcloud jupyter
# for word2vec.ipynb
pip install gensim transformers datasets torch
```

### 3. Run the web app
```bash
python app.py
```
Open **http://127.0.0.1:5000** and paste any URL to check it.

### 4. Retrain the model (optional)
```bash
mkdir Dataset
gunzip -c phishing_site_urls.csv.gz > Dataset/phishing_site_urls.csv
jupyter notebook "Phishing website detection system.ipynb"
```
The notebook writes fresh `phishing.pkl`, `phishing_mnb.pkl` and `vectorizer.pkl` files.

---

## 🧪 Example Predictions

| URL | Prediction |
|---|---|
| `yeniik.com.tr/wp-admin/js/login.alibaba.com/login.jsp.php` | 🔴 bad |
| `fazan-pacir.rs/temp/libraries/ipad` | 🔴 bad |
| `svision-online.de/mgfi/administrator/components/com_babackup/classes/fx29id1.txt` | 🔴 bad |
| `youtube.com/watch?v=qI0TQJI3vdU` | 🟢 good |
| `restorevisioncenters.com/html/technology.html` | 🟢 good |

---

## 🛠️ Tech Stack

**Language:** Python  
**ML / NLP:** scikit-learn, NLTK, gensim (Word2Vec), Hugging Face Transformers (RoBERTa)  
**Data & Viz:** pandas, NumPy, Matplotlib, Seaborn, WordCloud  
**Web:** Flask, HTML, Tailwind CSS, Bootstrap

---

## ⚠️ Limitations

- The model looks only at the URL string. It does not check page content, SSL certificates, WHOIS/domain age or DNS records.
- Bag-of-Words cannot handle tokens it has never seen, so brand-new phishing patterns may get past it.
- The dataset is imbalanced (~72% good), so for deployment recall on the `bad` class matters more than raw accuracy.

## 🔭 Future Work

- [ ] Add hand-crafted lexical features (URL length, number of dots, `@` and `-` symbols, IP-address hosts, TLD)
- [ ] Try TF-IDF with character n-grams
- [ ] Benchmark more models (Random Forest, XGBoost, SVM, MLP)
- [ ] Finish evaluating Word2Vec + RoBERTa and compare them with the baseline
- [ ] Apply the same tokenize + stem steps at inference time as in training
- [ ] Deploy the app (Render / Hugging Face Spaces) and add a REST API endpoint

---

## 📄 License

This project is licensed under the terms in the [LICENSE](LICENSE) file.

## 👤 Author

**Nagraj Nayak**: Dual Degree, Civil Engineering, IIT Kharagpur  
GitHub: [@nagrajnayak021-dev](https://github.com/nagrajnayak021-dev)
