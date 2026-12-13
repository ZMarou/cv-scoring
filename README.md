# cv-scoring

Script Python qui note l'adéquation d'un CV (PDF) avec une fiche de poste, en pourcentage.

## Méthodes
1. **TF-IDF + similarité cosinus** après nettoyage (stop words FR/EN, stemming).
2. **Embeddings BERT** (`bert-base-uncased`) + similarité cosinus.

## Stack
Python 3 · PyPDF2 · scikit-learn · NLTK · Hugging Face Transformers · PyTorch · NumPy

## Lancement
```bash
pip install -r requirements.txt
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords')"
# Placer cv.pdf et description.txt à la racine
python main.py
```

## Statut
🚧 Prototype. À faire : paramètres en ligne de commande, corriger le calcul des embeddings (les deux textes sont encodés dans une même séquence, il faut les encoder séparément), passer à un modèle multilingue ou à un LLM.

## Licence
MIT
