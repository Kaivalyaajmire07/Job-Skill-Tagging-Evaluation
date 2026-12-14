# Job Description Skill Tagging – AI Model Evaluation

## Project Overview

This project focuses on evaluating an AI model that automatically identifies skills from job descriptions.

The main goal is to check how accurately the model identifies the required skills, which skills it misses, and where it makes incorrect predictions.

For this analysis, I used 50 sample job descriptions and a predefined list of 54 approved skills. The dataset is synthetic and was provided for this assignment.

## Objectives

The analysis focuses on four main objectives:

1. Check whether the AI-generated skill tags match the actual job requirements.
2. Measure how many predicted tags are correct, incorrect, or missing.
3. Identify three common patterns in the model's mistakes.
4. Recommend improvements to make skill extraction more reliable.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Excel
- Jupyter Notebook

## Evaluation Methodology

I reviewed each job description against the approved skill list.

The evaluation follows these rules:

- **Correct:** A predicted skill that is relevant to the job description and exists in the approved skill list.
- **Wrong:** A predicted skill that is unrelated, unsupported by the description, or not included in the approved skill list.
- **Missing:** A required skill mentioned in the job description but not identified by the model.
- **Optional Skills:** Skills mentioned as a bonus, plus, or nice to have are treated as optional. Missing optional skills are not counted as errors.

I also standardized common skill names and abbreviations to avoid counting simple naming differences as mistakes.

## Key Results

The model was evaluated on all 50 job descriptions.

| Evaluation Metric | Result |
|---|---:|
| Job descriptions reviewed | 50 |
| Approved skills | 54 |
| Total predicted tags | 200 |
| Correct tags | 171 |
| Wrong tags | 29 |
| Required skills identified | 151 |
| Required skills missed | 26 |
| Tag Precision | 85.5% |
| Required Skill Recall | 85.3% |

### Understanding the Results

- **Tag Precision (85.5%):** Out of all predicted skill tags, 85.5% were correct.
- **Required Skill Recall (85.3%):** The model successfully identified 85.3% of the required skills mentioned in the descriptions.

## Common Model Errors

During the evaluation, I identified three major error patterns:

### 1. Unnecessary Soft Skills

The model sometimes adds general skills such as Leadership, Teamwork, and Communication even when they are not specifically requested.

Examples: JD001, JD003, JD031.

### 2. Unrelated or Unsupported Skills

Some predictions are unrelated to the actual job requirements or do not match the approved skill vocabulary.

Examples: JD004, JD007, JD018, JD023.

### 3. Missing Required Skills

The model sometimes fails to identify important skills that are clearly mentioned in the job description.

Examples:
- JD002 – React
- JD010 – HR Operations and Interviewing
- JD043 – PostgreSQL and REST APIs

## Recommended Improvement

I recommend introducing a controlled skill-matching process.

The model should select skills only from the approved skill list, recognize common skill aliases, and check whether all explicitly required skills have been identified before generating the final tags.

I would test this improvement using the same evaluation dataset and a separate test dataset. The goal would be to improve precision and recall while reducing incorrect and missing skill predictions.

## Project Structure

```text
job-description-skill-tagging-analysis/
│
├── job-descriptions-tagged.csv
├── skill-list.csv
├── reviewed_skill_standard.csv
├── tag_level_labels.csv
├── description_level_results.csv
├── skill_tagging_evaluation.xlsx
├── analysis.ipynb
├── analysis_report.md
├── evaluation_counts.png
└── README.md
```

## Limitations

- The dataset contains synthetic job descriptions.
- Some skill classifications require human judgement.
- Different descriptions may express the same skill using different words.
- The evaluation measures matching against the reviewed skill standard, not real-world hiring outcomes.

## Conclusion

This project helped me understand how to evaluate an AI-based skill extraction system beyond just checking its accuracy.

The results show that although the model performs reasonably well, it still misses some important required skills and occasionally predicts irrelevant ones.

Improving skill matching, handling synonyms, and reducing unsupported predictions can make the system more reliable for students searching for suitable job opportunities.

## AI Assistance Disclosure

AI tools were used to assist with Python code organization, calculations, data visualization, and report drafting. The evaluation methodology and generated results should be reviewed against the original dataset before final submission.
