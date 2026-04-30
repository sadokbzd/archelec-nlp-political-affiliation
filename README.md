# Political Affiliation Detection from French Electoral Manifestos

This project studies political affiliation detection from OCR transcriptions of French electoral manifestos from the Archelec corpus. The focus is on the 1978 French legislative elections.

## Project goal

The goal is to predict the political support label of candidates from the text of their electoral manifestos.

The project includes:
- corpus construction from Archelec metadata and OCR transcriptions;
- exploratory analysis of labels, text length, explicit political markers and cross-party mentions;
- lexical and semantic analysis using TF-IDF, SVD and transformer embeddings;
- supervised classification using TF-IDF with Logistic Regression and Linear SVM;
- error analysis and model interpretation.

## Main results

The final dataset contains 2,242 manifestos associated with 12 political labels.

The best model on the basic cleaned text reaches 95.1% accuracy.  
After strict preprocessing, where explicit political markers are removed, TF-IDF + Linear SVM reaches 93.8% accuracy and 92.0% macro-F1.

## How to run

Create a virtual environment and install dependencies:

```bash
python -m venv .venv
pip install -r requirements.txt