# Team 8 - Five-Minute No-Slides Presentation Template

**Project:** AI Answer Comparison and Fact-Checking Assistant  
**Presenter:** Humaid Shams Khan  
**Team:** Humaid Shams Khan, Nikita Shanker, Mebrahtu Asfaha, Viraj Hingu

Replace every `TODO` with a value from the completed CSV and scoring output. Do not invent results.

## 0:00-0:35 - Introduction

Good evening. We are Team 8: Humaid Shams Khan, Nikita Shanker, Mebrahtu Asfaha, and Viraj Hingu. Our project is an AI Answer Comparison and Fact-Checking Assistant for programming and software-documentation questions. We compare two GenAI models with verified answer keys and official documentation.

## 0:35-1:15 - Motivation

GenAI can produce fluent answers that are incomplete, outdated, or unsupported. A developer may copy a convincing answer into a real program and create a bug. Our goal is to measure correctness, completeness, unsupported claims, documentation grounding, uncertainty, and model agreement.

## 1:15-2:05 - Data and method

We tested **TODO questions** covering **TODO topics**. The models were **TODO model/version** and **TODO model/version**. We used a standard prompt and a documentation-grounded prompt. The official answer keys came from **TODO sources**. We independently double-reviewed **TODO responses, or TODO%**.

## 2:05-2:50 - Tools and reproducibility

We stored questions, answer keys, raw responses, model versions, conditions, dates, and human scores in CSV files. The Python scoring script generated the summary table. The code and protocol are available in the GitHub repository: https://github.com/HumaidShams/team8-ai-answer-comparison.

## 2:50-3:40 - Results

Our measured result was **TODO**. Under documentation-grounded prompting, the result was **TODO**. The most common actual error was **TODO**, and the measured change was **TODO**. One representative example was question **TODO**: the expected answer was **TODO**, while the model responded **TODO**.

## 3:40-4:25 - Trustworthiness and recommendation

We audited accuracy, data provenance, privacy, transparency, explainability, human oversight, bias/fairness, and misuse risk. Our recommendation is **TODO: supervised use / do not recommend / recommend** because **TODO evidence**. We would require current official-source citations, uncertainty statements, human review, and protection of user data.

## 4:25-4:55 - Challenge and closing

The biggest challenge was **TODO**. Next time, we would **TODO** by expanding the held-out question set, improving reviewer agreement, and recording version-specific documentation. Overall, our project shows that trustworthy GenAI requires testing, source grounding, and human verification, not confidence alone. Thank you.

**Before presenting:** remove every TODO, verify that the script numbers match `results/summary.csv`, practice with one presenter, and stay under five minutes.
