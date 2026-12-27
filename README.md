# Bing: Sarcasm Detector

**Did they mean it?** Type a sentence and Bing tells you whether it sounds sarcastic, how confident it is, and what it thinks about that, in a dry deadpan voice.

## Features
- Detects sarcasm with or without the previous message
- Shows a verdict (Sarcastic, Sincere or Unsure) with a confidence score
- Replies with a short, witty line
- Simple one-button interface

## Run it
1. Open `Bing_Sarcasm_Detector.ipynb` in [Google Colab](https://colab.research.google.com).
2. Choose **Runtime → Run all**.
3. Open the `gradio.live` link printed under the last cell.

The link is temporary and works only while the notebook is running.

## How it works
1. **Preprocess:** tokenize, remove stopwords (keeping cues such as "so" and "not") and lemmatize.
2. **Extract features:** TF-IDF on words and word pairs.
3. **Classify:** Logistic Regression, with Naive Bayes as a baseline.
4. **Respond:** below 60% confidence, Bing answers "Unsure".

## Dataset
[Sarcasm on Reddit](https://www.kaggle.com/datasets/danofer/sarcasm), based on the Self-Annotated Reddit Corpus. We sample 200,000 comments and split them 80/20 for training and testing. The notebook downloads the data automatically.

## Results
| Logistic Regression | Test accuracy |
| --- | --- |
| Sentence only | 69% |
| Sentence with context | 68% |

Adding context did not improve accuracy.

## Limitations
- Trained on Reddit English, so other writing styles may give weaker results.
- Learns word patterns, so it can miss irony that depends on real understanding.
- The confidence score is not a guarantee of correctness.

## Built with
Python, pandas, NLTK, scikit-learn, Matplotlib and Gradio.

## Team
| Name | Roll number |
| --- | --- |
| Muhammad Uzair Attari | BSE-23S-036 |
| Syed Yousuf Ahmed | BSE-23S-059 |

**Course:** Natural Language Processing, Section 8A  
**Instructor:** Miss Mahnoor
