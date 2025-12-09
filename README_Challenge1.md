
# Challenge 1 – Machine Translation Benchmark (EN → ES)

## 📌 Overview
This challenge evaluates machine translation (MT) quality by benchmarking a model against reference translations.

## 📂 Files Included
- `challenge_1_notebook.ipynb` – Full step-by-step workflow
- `source_scripts/` – Translation + evaluation scripts
- `results/` – Generated translations and metric logs
- `Challenge1_FullDetailed_Report.pdf` – Detailed documentation

## 🚀 Steps Performed
1. Loaded dataset (`src`, `tgt`)
2. Preprocessed text
3. Ran T5-small model to generate Spanish translations
4. Batched inference for efficiency
5. Computed BLEU, chrF, WER, CER metrics
6. Analyzed output quality

## 📊 Metrics Used
- **BLEU** – n‑gram similarity score  
- **chrF** – character-level F score  
- **WER** – word error rate  
- **CER** – character error rate  

## 📝 Results
- BLEU: 0.02  
- chrF: 2.04  
- WER: 11.720  
- CER: 5.172  

These results reflect expected performance for a small, untuned model. The objective is pipeline correctness.

## ▶️ How to Run
```
pip install -r requirements.txt
python translate.py
python evaluate.py
```

## 💡 Future Improvements
- Fine‑tune with domain-specific data  
- Use larger MT models (Marian, mT5, NLLB)  
- Improve normalization & tokenization  
