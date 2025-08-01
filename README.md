This Colab notebook demonstrates how to use multiple domain-specific BERT models for biomedical NLP using Hugging Face Transformers. We compare PubMedBERT, BioBERT, SciBERT, ClinicalBERT, and BlueBERT on a simple fill-mask sentence:

"The BRCA1 gene is associated with [MASK] cancer."

We extract the top 3 predictions from each model and analyze their prediction confidence scores and runtime to showcase their performance.
