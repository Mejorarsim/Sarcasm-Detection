# Sarcasm in News Headlines: Exploratory Analysis

An exploratory text analysis of sarcastic and non sarcastic news headlines. The notebook loads a labelled headline dataset, compares the two classes, builds word clouds for each, and prepares the text for modelling with a bag of words representation.

This repository covers exploration and preprocessing. It does not train a classifier yet.

## What the notebook does

1. **Load the data.** Reads `Sarcasm_Headlines_Dataset.csv` into pandas.
2. **Dataset overview.** Shape, columns, data types and missing values.
3. **Class balance.** A count plot of sarcastic against non sarcastic headlines.
4. **Word clouds.** One for all headlines, one for sarcastic and one for non sarcastic headlines.
5. **Text preprocessing.** Removes punctuation and digits, tokenises, and removes stopwords with NLTK.
6. **Vectorisation.** Converts the cleaned text to counts with scikit-learn's `CountVectorizer`.
7. **Feature analysis.** Tests the idea that sarcastic headlines are longer, using headline length as a feature.

## Data

| File | Contents |
| --- | --- |
| `Sarcasm_Headlines_Dataset.csv` | About 28,600 headlines with columns `is_sarcastic`, `headline` and `article_link`. Used by the notebook. |
| `Sarcasm_Headlines_Dataset.json` | 26,709 headlines in JSON Lines format with the same three fields. |

The headlines come from The Onion (sarcastic) and HuffPost (non sarcastic), as shown by the article links in the data.

## Run it

```bash
git clone https://github.com/Mejorarsim/Sarcasm-Detection.git
cd Sarcasm-Detection
pip install pandas numpy seaborn matplotlib scikit-learn nltk wordcloud jupyter
jupyter notebook "Sarcasm Detection.ipynb"
```

The notebook needs the NLTK stopword list. If it is missing, run `nltk.download('stopwords')` once.

## Next steps

- Train a baseline classifier on the count vectors and report accuracy and F1 on a held out split
- Compare it with TF-IDF features and a small neural model

## Author

Simran Garg, [github.com/Mejorarsim](https://github.com/Mejorarsim)
