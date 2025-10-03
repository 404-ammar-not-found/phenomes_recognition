# Phoneme Similarity Checker

A lightweight Python tool that compares words at the **phoneme level** using the CMU Pronouncing Dictionary.  
It computes **phonetic edit distance** and a normalised **similarity score** between words.  

---

## 🚀 Features
- 🔤 Convert words → CMU phonemes  
- 🧩 Extract simplified linguistic features (manner, place, voicing)  
- 📏 Compute phoneme-level edit distance  
- 🎯 Return normalised phonetic similarity in `[0.0, 1.0]`  
- ✅ Out-of-the-box with `nltk`’s CMUdict  

---

## 📦 Installation

### Using `pip`
[![PyPI version](https://img.shields.io/pypi/v/nltk?label=nltk&color=blue)](https://pypi.org/project/nltk/)
[![PyPI version](https://img.shields.io/pypi/v/numpy?label=numpy&color=green)](https://pypi.org/project/numpy/)

```bash
# create a clean environment (recommended)
conda create -n phonemes python=3.10 -y
conda activate phonemes

# install dependencies
python -m pip install nltk numpy
```

The script will auto-download the CMU Pronouncing Dictionary if not present.

# 🛠️ Usage

import nltk
from phoneme_checker import phonetic_similarity

# Example: compare words
```py
print(phonetic_similarity("light", "right"))  # ~0.26666666666666666
print(phonetic_similarity("cat", "dog"))      # 0.4666666666666666 
```

Expected output for the demo pairs in the script:
```
W1       W2       Cost  
--------------------
singing  sleep    0.60  
sip      zip      0.07  
light    right    0.27  
cat      dog      0.47  
think    sink     0.12
```

📖 How it works

Text → phonemes using CMUdict (```nltk.corpus.cmudict```).

Feature mapping: vowels vs consonant features (voicing, place, manner).

Edit distance: weighted substitutions based on feature similarity.

normalised score: distance / max_length.


