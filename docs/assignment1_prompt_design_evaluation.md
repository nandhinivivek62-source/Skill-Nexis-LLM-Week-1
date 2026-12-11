# Assignment 1: Prompt Design & Evaluation

## 1. Important LLM concepts

### Tokens
Tokens are the small units of text processed by a language model. A token may be a word, part of a word, punctuation mark, or other text unit. Models process token IDs rather than understanding a sentence as one indivisible object.

### Context window
The context window is the maximum amount of token information a model can consider in one request. It can include the input, conversation history, and space needed for the output. If the input is too long, some content may need to be shortened or split into chunks.

### Inference
Inference is the stage in which a trained model is used to generate a prediction or response for a new input. For a summarizer, inference means supplying a passage and asking the model to produce a summary.

### Hallucinations
A hallucination is an answer that sounds confident but contains information that is unsupported by, or inconsistent with, the provided source or reliable facts. Check generated answers against the original source, especially names, dates, numbers, and cause-and-effect claims.

## 2. Prompt templates

### A. Summarization
> Summarize the text below in 5 bullet points. Keep the main facts and do not add information that is not present in the text.  
> Text: [paste text]

### B. Information extraction
> Extract the organization names, dates, locations, and numerical values from the text. Return a table with the columns `Type` and `Extracted value`. If a field is not present, write `Not stated`. Do not guess.  
> Text: [paste text]

### C. Classification
> Classify the text into exactly one of these categories: `Education`, `Technology`, `Health`, or `Environment`. Return only the category and one short reason based on the text.  
> Text: [paste text]

### D. Question answering
> Answer the question using only the passage below. If the passage does not contain the answer, say `Not stated in the passage`. Give the answer in no more than 3 sentences.  
> Passage: [paste text]  
> Question: [write question]

## 3. Basic prompts vs improved prompts — 10-example evaluation

An improved prompt states the task, gives context or allowed choices, defines the output format, and adds limits such as “do not guess”. The table below is a structured evaluation worksheet. The expected behavior is a review guide; actual model outputs and scores should be entered after running both prompts with the same model.

| No. | Task | Basic prompt | Improved prompt | What to check |
|---:|---|---|---|---|
| 1 | Summary | Summarize this. | Summarize in 3 bullet points; keep only key facts; add no new facts. | Important facts retained; no invented details. |
| 2 | Summary | Make it short. | Write a 40–50 word summary for a beginner; preserve names and numbers. | Word range and factual accuracy. |
| 3 | Extraction | Find dates. | Extract every date exactly as written; return a table; write “Not stated” if absent. | No missed or invented dates. |
| 4 | Extraction | Get the names. | Extract person, organization, and place names under separate headings; do not infer. | Correct entity type and spelling. |
| 5 | Classification | What is this about? | Choose one label from Education, Technology, Health, Environment; give one evidence-based reason. | Only one allowed label; reason matches text. |
| 6 | Classification | Categorize this text. | Assign exactly one category from the supplied list and return JSON with `category` and `reason`. | Valid format and permitted category. |
| 7 | Question answering | Answer this question. | Use only the passage; if missing, reply “Not stated in the passage”. | Answer supported by passage. |
| 8 | Question answering | Explain the answer. | Answer in at most 2 sentences and quote no unsupported details. | Conciseness and evidence. |
| 9 | Rewriting | Improve this paragraph. | Correct grammar without changing meaning, facts, or technical terms. | Meaning preserved. |
| 10 | Formatting | Make a list. | Return exactly 5 numbered points; each point must be one sentence. | Exact count and format. |

### Recording results

Run the ten pairs using the same model and the same source input for each pair. Fill in this table with the actual observed results.

| No. | Basic prompt correctness (0–2) | Improved prompt correctness (0–2) | Basic instruction errors | Improved instruction errors |
|---:|---:|---:|---|---|
| 1 | To be tested | To be tested | Record observed error | Record observed error |
| 2 | To be tested | To be tested | Record observed error | Record observed error |
| 3 | To be tested | To be tested | Record observed error | Record observed error |
| 4 | To be tested | To be tested | Record observed error | Record observed error |
| 5 | To be tested | To be tested | Record observed error | Record observed error |
| 6 | To be tested | To be tested | Record observed error | Record observed error |
| 7 | To be tested | To be tested | Record observed error | Record observed error |
| 8 | To be tested | To be tested | Record observed error | Record observed error |
| 9 | To be tested | To be tested | Record observed error | Record observed error |
| 10 | To be tested | To be tested | Record observed error | Record observed error |

**Suggested scoring:** 0 = incorrect or unsupported; 1 = partly correct; 2 = correct and supported. Instruction-following errors include wrong format, wrong number of points, exceeding the word limit, using a disallowed label, or adding information not requested.

## 4. Prompting vs RAG vs fine-tuning

| Method | Meaning | When it is useful |
|---|---|---|
| Prompting | Giving instructions and context to an existing model at request time. | Quickly controlling the task, tone, format, and response limits. |
| RAG (Retrieval-Augmented Generation) | Retrieving relevant information from an external knowledge source and adding it to the model's context before generation. | Answering with information from documents or a changing knowledge base. |
| Fine-tuning | Further training a pretrained model on a curated dataset so its behavior or task performance is adapted. | Adapting a model's behavior or performance for a repeated specialized task when suitable training data and resources are available. |

Prompting changes the instructions for a request. RAG supplies relevant external information at request time. Fine-tuning changes model parameters through additional training.

## Conclusion

Clear prompts make model tasks easier to evaluate because they specify the task, constraints, and output format. However, a well-written prompt does not guarantee a factually correct answer. Generated outputs should be checked against their source.
