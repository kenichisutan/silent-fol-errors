# Silent errors in NL to FOL translation

Course project for From Symbolic to Neuro-Symbolic AI (Université Paris-Saclay).

A language model translates a natural language problem into Prover9 formulas, and Prover9 decides True / False / Uncertain. Some translations run fine but say something different from the text. We test simple symbolic checks that catch these silent errors without asking an LLM to judge the translation, and we compare small and larger local models.

## Files

- `project.ipynb`: the whole pipeline, the checks and the results
- `p9.py`: Prover9 helper from Lab 1
- `difficulty60.json`: test set provided for the project (60 problems, FOLIO and ProverQA)
- `dev.json`: 7 Lab 1 problems used to try the prompt
- `results/`: model answers (cache) and result tables; `annotate.csv` lists the silent errors with their error class and culprit premises
- `gold/folio_curated.jsonl` (downloaded by the notebook on first run): curated FOLIO validation set from Brunello et al., "Fixing FOLIO and MALLS" (2026), [DSAVlab-UNIUD/FOLIO_validation-curated](https://huggingface.co/datasets/DSAVlab-UNIUD/FOLIO_validation-curated), CC BY 4.0. Used to leave out problems whose sentences are ambiguous.
- `gold/proverqa_hard.json` (downloaded by the notebook on first run): ProverQA hard split from Qi et al., "Large Language Models Meet Symbolic Provers for Logical Reasoning Evaluation" (ICLR 2025), [opendatalab/ProverQA](https://huggingface.co/datasets/opendatalab/ProverQA). Its gold formulas are used in the extra analysis of lost links.

## Running

```
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
ollama pull ministral-3:3b   # and the other models listed in the notebook
.venv/bin/jupyter notebook project.ipynb
```

Ollama must be running (`ollama serve`). Model answers are cached in `results/cache/`, so the notebook only calls the models once.
