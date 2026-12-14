# CSC 659-859 Ethical and Trustworthy AI
## Final Team Project Report

**Project:** AI Answer Comparison and Fact-Checking Assistant  
**Team:** Team 8  
**Team lead:** Humaid Shams Khan - hkhan12@mail.sfsu.edu  
**Team members:** Nikita Shanker - nshanker@sfsu.edu; Mebrahtu Asfaha - masfaha@sfsu.edu; Viraj Hingu - vhingu@sfsu.edu  
**Date:** December 16, 2026  
**GitHub:** https://github.com/HumaidShams/team8-ai-answer-comparison

> Complete every `TODO` field from `data/questions.csv` and `data/responses.csv`. Do not report template values as experimental findings. Run `python src/score_responses.py --input data/responses.csv --output results/summary.csv` after entering actual responses and scores.

## 1. Executive Summary

TODO: Summarize the goal, problem importance, application, data/tools, evaluation method, measured results, trustworthiness findings, and recommendation in one page maximum.

## 2. Motivation, Problem Description, and Case Study Goals

Generative-AI answers can be fluent while still containing incorrect facts, omitted requirements, unsupported claims, or outdated technical behavior. This project focuses on programming and software-documentation questions because answers can be checked against official documentation.

TODO: Add the final motivation, affected users, risks, related work, and completed goals.

## 3. GenAI Application to Be Evaluated

The AI Answer Comparison and Fact-Checking Assistant compares two GenAI responses with a verified answer key and official documentation. It reports correctness, completeness, unsupported claims, grounding, uncertainty, and model agreement.

TODO: Enter the exact model names, versions, access dates, prompts, settings, and any retrieval or customization used.

## 4. Test and Verification Data

The starter question set is in `data/questions.csv`. It currently contains three Python questions covering enumeration, dictionary union, and list slicing. Each question includes an expected answer and an official Python documentation URL.

TODO: Confirm the final question count, topics, source dates, reviewers, and any development/verification split.

| Item | Team value |
|---|---|
| Questions tested | TODO |
| Models and versions | TODO |
| Standard responses | TODO |
| Documentation-grounded responses | TODO |
| Independent double reviews | TODO |
| Official sources | Python documentation plus TODO |

## 5. Methods and Plans for Evaluation

For each question, run a standard prompt without supplied documentation and a documentation-grounded prompt that supplies the relevant official source. Save the raw response, model/version, condition, date, and prompt. Human reviewers score correctness, completeness, unsupported claims, grounding, and uncertainty. At least 20% of responses should receive independent second review.

TODO: Insert the exact prompts, rubric definitions, disagreement procedure, and model settings.

## 6. Results of Evaluation Experiments

Run the scoring script and insert `results/summary.csv` here. Do not fill these fields until the response and scoring columns are complete.

| Model | Condition | N | Correctness % | Completeness % | No unsupported claims % | Grounding % | Uncertainty result |
|---|---:|---:|---:|---:|---:|---:|---|
| TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO |

**Reviewer agreement:** TODO: report the number and percentage double-reviewed, agreement count/percentage, and how disagreements were resolved.

**Representative examples:** TODO: include at least one correct response and one actual error, with the question ID, short response excerpt, expected answer, and official source.

## 7. Audit for Ethics and Trustworthiness

| Component | Method/evidence | Finding and risk level |
|---|---|---|
| Accuracy and reliability | TODO | TODO |
| Bias/fairness | TODO | TODO |
| Privacy | TODO | TODO |
| Data provenance | TODO | TODO |
| Transparency | TODO | TODO |
| Explainability | TODO | TODO |
| Human oversight | TODO | TODO |
| Misuse and safety | TODO | TODO |

## 8. Summary and Recommendations

TODO: Choose one: recommend; recommend only for supervised use; or do not recommend. Support it with measured results, audit findings, limitations, version-aware documentation, monitoring, citations, and human-review safeguards.

## Appendix I. Team Member Contributions

- **Humaid Shams Khan:** TODO: leadership, report/presentation integration, completed experiment/report tasks.
- **Nikita Shanker:** TODO: questions, answer keys, official documentation, citations.
- **Mebrahtu Asfaha:** TODO: rubric, scoring, metrics, charts, reviewer agreement.
- **Viraj Hingu:** TODO: experiment pipeline, model-response logging, reproducibility.

## Appendix II. Tools and Code

Python, pandas, CSV files, `src/score_responses.py`, model-access method, prompts, official documentation, and the GitHub repository. TODO: add exact versions and reproduction commands.

## Appendix III. GenAI Usage and Self-Assessment

TODO: State honestly how GenAI was used, what team members reviewed or corrected, how citations and code were verified, and how the final results were checked.

## References

1. Python Software Foundation. Python documentation: `enumerate`. https://docs.python.org/3/library/functions.html#enumerate
2. Python Software Foundation. Python documentation: dictionaries. https://docs.python.org/3/library/stdtypes.html#dict
3. Python Software Foundation. Python tutorial: lists and slicing. https://docs.python.org/3/tutorial/introduction.html#lists
4. TODO: Add verified project papers and model documentation actually used.
