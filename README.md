# Skill Nexis — Generative AI & LLM Development (Week 1)

This repository contains the Week 1 Assignment 1 and Mini Project 1.

## Project structure
- `docs/assignment1_prompt_design_evaluation.md` — concepts, prompt templates, 10-example comparison, evaluation notes, and prompting/RAG/fine-tuning comparison.
- `notebooks/ai_text_summarizer.ipynb` — Python notebook for an AI text summarizer.
- `requirements.txt` — Python dependencies.

## Run the mini project
### Google Colab (recommended)
1. Upload `notebooks/ai_text_summarizer.ipynb` to Google Colab, or open it from your GitHub repository.
2. Select **Runtime → Run all**.
3. The first run downloads the pretrained summarization model, so an internet connection is required.
4. Enter text in the input cell and choose `short`, `medium`, or `long`.
5. Run the evaluation cells to generate five summaries and complete the factual-accuracy review.

### Local computer
```bash
pip install -r requirements.txt
jupyter notebook
```
Open `notebooks/ai_text_summarizer.ipynb` and run all cells.

## Model
The notebook uses the pretrained `sshleifer/distilbart-cnn-12-6` summarization model through Hugging Face Transformers. It is an existing text-generation/summarization model; this project does not train a new model.

## Evaluation note
The notebook generates five summaries and provides a review table. Factual accuracy must be checked against each original input. Do not mark a summary as factually correct without comparing its names, dates, quantities, and main claims with the source text.

## Submission
Push this folder to a public GitHub repository (if your course permits public repositories), then submit the repository URL on the Skill Nexis submission website. Check the portal's exact instructions before submitting.
