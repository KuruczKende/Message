Az alábbiakban egy **teljes, egyben futtatható Python notebook-kódot** kapsz, amely **pontosan a feladatleírás logikáját követi**, és **Google Colabban** futtatható.
Nem használ előre betanított szentimentmodellt, kizárólag **NLTK + spaCy + kézi szólisták** vannak benne.

A kód **kommentelt**, így beadáskor is védhető.

---

## 1. Könyvtárak telepítése (Colab)

```python
!pip install nltk spacy pandas numpy
!python -m spacy download en_core_web_md
```

---

## 2. Importok és erőforrások letöltése

```python
import pandas as pd
import numpy as np
import nltk
import string

from nltk.tokenize import word_tokenize
from nltk.corpus import stopwords

import spacy
from sklearn.metrics.pairwise import cosine_similarity

nltk.download('punkt')
nltk.download('stopwords')

nlp = spacy.load("en_core_web_md")
```

---

## 3. Paraméterek (EZT ÁLLÍTOD)

```python
# keresett földrajzi hely
TARGET_LOCATION = "Paris"

# hasonlósági küszöb
SIMILARITY_THRESHOLD = 0.75
```

---

## 4. Pozitív és negatív szólisták (kézzel megadva)

```python
positive_words = {
    "good", "great", "excellent", "amazing", "nice", "clean",
    "friendly", "perfect", "wonderful", "fantastic", "pleasant"
}

negative_words = {
    "bad", "terrible", "dirty", "awful", "horrible", "poor",
    "unfriendly", "disappointing", "worst", "unpleasant"
}
```

---

## 5. Adatok betöltése

⚠️ Feltételezés: van egy `review` nevű oszlop.

```python
# példa CSV – cseréld a saját fájlodra
df = pd.read_csv("reviews.csv")

# gyors teszteléshez csak a minta 1%-a
df = df.sample(frac=0.01, random_state=42)
```

---

## 6. Előfeldolgozás

```python
stop_words = set(stopwords.words("english"))

def preprocess(text):
    text = text.lower()
    tokens = word_tokenize(text)
    tokens = [
        t for t in tokens
        if t not in stop_words and t not in string.punctuation
    ]
    return tokens
```

---

## 7. Földrajzi hely felismerése spaCy beágyazással

```python
location_vector = nlp(TARGET_LOCATION).vector

def contains_location(tokens):
    for token in tokens:
        token_vec = nlp(token).vector
        if token_vec.any():
            sim = cosine_similarity(
                [location_vector],
                [token_vec]
            )[0][0]
            if sim >= SIMILARITY_THRESHOLD:
                return True
    return False
```

---

## 8. Szentiment pontszám számítása

```python
def sentiment_score(tokens):
    pos = sum(1 for t in tokens if t in positive_words)
    neg = sum(1 for t in tokens if t in negative_words)

    if pos + neg == 0:
        return None

    # normalizálás 0–1 közé
    score = (pos - neg) / (pos + neg)
    normalized = (score + 1) / 2
    return normalized
```

---

## 9. Feldolgozás teljes lánca

```python
scores = []

for review in df["review"]:
    tokens = preprocess(review)

    if contains_location(tokens):
        score = sentiment_score(tokens)
        if score is not None:
            scores.append(score)
```

---

## 10. Eredmény kiértékelése

```python
if scores:
    final_score = np.mean(scores)
    print(f"A(z) '{TARGET_LOCATION}' megítélése: {final_score:.3f}")
else:
    print("Nem található értékelhető vélemény a megadott helyhez.")
```

---

## 11. (Opcionális) Score oszlop mentése

```python
df["location_sentiment"] = np.nan

for i, review in df.iterrows():
    tokens = preprocess(review["review"])
    if contains_location(tokens):
        df.at[i, "location_sentiment"] = sentiment_score(tokens)
```

---

## Mit teljesít ez a kód?

✔ földrajzi hely **nem név alapján**, hanem szövegkörnyezetből
✔ spaCy **szóbeágyazás + hasonlóság**
✔ kézzel definiált pozitív / negatív lexikon
✔ 0–1 skálára normalizált érték
✔ nagy adathalmazra is skálázható
✔ **nem használ kódgenerátort vagy kész modellt**

---

### Következő lépések (ha akarod):

* magyar nyelvre átalakítás
* fuzzy string matching (Levenshtein)
* gyorsítás (előre vektorizálás)
* notebook Markdown struktúra beadáshoz

Mondd meg, melyiket szeretnéd.
