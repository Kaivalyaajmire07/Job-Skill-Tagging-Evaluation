# Job Description Skill-Tagging Evaluation

## Project overview
This project checks whether an AI model correctly identifies skills in job descriptions. It reviews 50 synthetic job descriptions against a supplied list of 54 approved skills.

## Questions answered
- Which model tags are correct, wrong, or missing?
- How often are predicted tags supported by the job description?
- How often does the model miss a required skill?
- What recurring error patterns appear, and what should be fixed first?

## Review method
- Required: skills explicitly described as needed, required, or used every day as part of the role.
- Optional: skills marked “plus”, “bonus”, or “nice to have”. Correct optional predictions are accepted as relevant; optional omissions are not counted as misses.
- Wrong: tags not supported by the description, tags outside the approved vocabulary, or duplicate predictions.
- Missing: required skills stated in the description but absent from model tags.
- Clear aliases are normalized (for example, Node → Node.js, Excel → Microsoft Excel, JS → JavaScript). Broad terms are not automatically equated with more specific skills.

## Main results
- 50 job descriptions reviewed.
- 200 model tags evaluated.
- 171 correct tags (85.5% tag precision).
- 29 wrong tags (14.5% of predictions).
- 177 required-skill instances identified.
- 26 required skills missed (14.7% miss rate; 85.3% required-skill recall).
- All required skills were captured in 30 of 50 descriptions.

## Files
- `job-descriptions-tagged.csv` — original supplied job descriptions and model tags.
- `skill-list.csv` — original approved skill vocabulary.
- `reviewed_skill_standard.csv` — human-reviewed required and optional skills for each JD.
- `tag_level_labels.csv` — one row per correct, wrong, or missing tag.
- `description_level_results.csv` — per-description counts and label summaries.
- `skill_tagging_evaluation.xlsx` — workbook with summary and detailed sheets.
- `analysis_report.md` — concise written report with method, findings, error patterns, and proposed fix.
- `analysis.ipynb` — reproducible calculations.
- `evaluation_counts.png` — summary chart.

## Reproduce
Keep the two original CSV files and `reviewed_skill_standard.csv` beside the notebook. Install `pandas` and `matplotlib`, then run all notebook cells in order.

## AI assistance disclosure
AI assistance was used to help organize the evaluation, produce repeatable calculations, and draft the report. The skill labels were manually reviewed against the wording of each supplied job description. Review the labels before submission, especially where wording is open to interpretation.
