# Instructor Effectiveness Analysis

## Project Overview
This project analyzes instructor effectiveness using batch-level educational data. It explores key factors associated with instructor performance and uses machine learning classification models to categorize instructors into effectiveness tiers.

The objective is to understand the factors influencing teaching effectiveness and explore how data-driven insights can support decision-making in EdTech.

## Objectives
- Perform Exploratory Data Analysis (EDA).
- Identify patterns, relationships and potential influencing factors.
- Develop an Instructor Effectiveness Score.
- Categorize instructors into Low, Medium and High effectiveness tiers.
- Train and compare machine learning classification models.
- Evaluate model performance and interpret results.
- Explore practical applications and limitations in educational environments.

## Dataset
The dataset contains 2,000 batch-level records with instructor, course and performance-related information.

### Key Features
- `batch_id`
- `instructor_id`
- `course_id`
- `completion_rate`
- `avg_score_improvement`
- `avg_quiz_score`
- `dropout_rate`
- `avg_watch_time`
- `assignment_submission_rate`
- `forum_activity_rate`
- `avg_feedback_score`
- `feedback_response_rate`

## Project Workflow
1. Data Inspection and Cleaning
2. Exploratory Data Analysis
3. Feature Analysis and Relationships
4. Instructor-Level Aggregation
5. Effectiveness Score Calculation
6. Effectiveness Tier Classification
7. Machine Learning Model Training
8. Model Evaluation and Comparison
9. Feature Importance Analysis
10. Interpretation and Real-World Applications

## Machine Learning Models
The project explores classical machine learning classification algorithms, including:

- Logistic Regression
- Random Forest Classifier

The models are evaluated using classification metrics such as accuracy, precision, recall, F1-score and balanced accuracy.

## Key Findings
- Instructor effectiveness is influenced by multiple performance-related indicators rather than a single metric.
- Forum activity, watch time and assignment submission patterns provide useful predictive information.
- Machine learning models can identify patterns associated with different effectiveness tiers.
- Model performance and class-wise metrics highlight the limitations of relying solely on overall accuracy.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Limitations
- The dataset may not capture all dimensions of teaching quality.
- Engagement metrics may be influenced by course difficulty, learner characteristics and other confounding factors.
- Predictive classifications should not be treated as definitive measures of instructor performance.
- Model predictions require careful interpretation before real-world use.

## Real-World Applications
- Educational analytics
- Instructor support and training
- Learning engagement analysis
- Data-driven EdTech decision-making
- Identifying areas for instructional improvement

## Repository Contents
- `assignment.ipynb` — Complete analysis, model development and evaluation.
- `instructor_effectiveness_dataset_2000_rows.xlsx` — Dataset used for the analysis.

## Disclaimer
This project is intended for academic and analytical purposes. Machine learning predictions should be used to support improvement and decision-making rather than as the sole basis for evaluating instructors.

## Author
**Pranay Chakraborty**

BCA | Machine Learning & AI Enthusiast
