# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios
	
### NAME: khamalraaj S
### ROLL.NO: 212224230122

## Aim
To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's third-year project work.

## AI Tools Required
- ChatGPT


# EXPERIMENT OVERVIEW

In this experiment, the engineering problem was selected from our project, **CryoSync**. Different prompting techniques were used with ChatGPT to obtain solutions for the same problem.

The responses were compared based on relevance, accuracy, completeness, clarity, feasibility, and usefulness. This helped us understand how different prompting techniques affect the quality of AI-generated solutions.

# EXPERIMENT PROCEDURE

## Step 1 – Select the Engineering Problem

**Project Title:** CryoSync: A Lightweight Smart Cold Chain Tracking and Quality Assurance System Using Machine Learning and Tamper-Evident Custody Verification.

**Selected Engineering Problem:** Improving Spoilage Detection Recall in CryoSync.

**Problem Statement:**

The existing CryoSync spoilage detection model has high precision but low recall. This means that the model correctly identifies some spoilage cases but misses many actual spoilage-risk samples. Therefore, we need to improve the recall while maintaining acceptable precision and reducing false alerts.

## Step 2 – Write the Base Prompt

**Base Prompt:**

My project is CryoSync, a machine learning-based system for monitoring the quality of perishable goods. The existing spoilage detection model has low recall. Suggest ways to improve the recall while maintaining acceptable precision. Provide suitable techniques and explain how to evaluate the improvements.

## Step 3 – Apply Different Prompting Techniques

The following six prompting techniques were applied to the selected engineering problem.

### 1. Basic Prompting

**Prompt:**

My CryoSync project uses a machine learning model to detect spoilage in perishable goods. The model has low recall. Suggest ways to improve its recall.

**Output:**

ChatGPT suggested threshold tuning, class weighting, cost-sensitive learning, and comparing different model evaluation metrics.

### 2. Persona-Based Prompting

**Prompt:**

Act as a machine learning engineer specializing in food quality prediction. My CryoSync project uses a Random Forest model with 150 trees. The model has an accuracy of 0.662, precision of 1.000, recall of 0.033, and ROC-AUC of 0.759. Suggest suitable ways to improve spoilage detection recall.

**Output:**

ChatGPT suggested threshold tuning, class-weighted Random Forest, food-quality-based rules, and a step-by-step improvement plan.

### 3. Step-by-Step Prompting

**Prompt:**

Explain step by step how to improve the spoilage detection recall in my CryoSync project. Include suitable machine learning techniques, implementation steps, evaluation metrics, and possible limitations.

**Output:**

ChatGPT suggested handling class imbalance, adjusting the classification threshold, using SMOTE, improving features, tuning model parameters, and validating the results.

### 4. Context-Rich Prompting

**Prompt:**

My project CryoSync predicts spoilage risk using storage temperature, temperature deviation, relative humidity, physical damage score, microbial load, ethylene concentration, vegetable type, storage condition, and packaging type. The dataset contains 600 samples and 17 vegetable classes. The existing Random Forest model has 150 trees and gives accuracy of 0.662, precision of 1.000, recall of 0.033, and ROC-AUC of 0.759. Suggest suitable ways to improve recall.

**Output:**

ChatGPT suggested using class-weighted Random Forest and threshold optimization. It also explained possible reasons for low recall and recommended suitable evaluation metrics.

### 5. Constraint-Based Prompting

**Prompt:**

Suggest ways to improve spoilage detection recall in my CryoSync project. Try to keep the existing Random Forest model. Do not use deep learning or additional hardware. Use the existing dataset and features. The solution should be lightweight and should avoid too many false-positive alerts.

**Output:**

ChatGPT suggested cost-sensitive Random Forest, threshold tuning with a precision requirement, and validation using the existing dataset.

### 6. Structured Output Prompting

**Prompt:**

For my CryoSync project, suggest ways to improve spoilage detection recall. Present the answer using the following headings: Problem, Possible Causes, Recommended Techniques, Implementation Steps, Sample Code, Evaluation Metrics, Advantages, Limitations, Expected Benefits, and Final Recommendation.

**Output:**

ChatGPT provided a well-organized solution covering the problem, possible causes, implementation methods, sample code, evaluation metrics, advantages, limitations, and recommendations. It suggested class-weighted Random Forest and threshold optimization.

## Run Experiments with ChatGPT

The six prompts were entered into ChatGPT separately using the same engineering problem. The responses were collected and compared to understand how each prompting technique influenced the generated solutions.

## Evaluate Responses

The responses were evaluated based on six criteria: Quality, Accuracy, Depth, Completeness, Feasibility, and Usefulness. Each criterion was given a score from 1 to 5.

### Comparison Table

| Prompting Technique | Quality | Accuracy | Depth | Completeness | Feasibility | Usefulness | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| Basic Prompting | 4 | 4 | 3 | 3 | 4 | 4 | 22/30 |
| Persona-Based Prompting | 5 | 4 | 4 | 4 | 4 | 4 | 25/30 |
| Step-by-Step Prompting | 5 | 4 | 5 | 5 | 4 | 5 | 28/30 |
| Context-Rich Prompting | 5 | 4 | 5 | 5 | 5 | 4 | 28/30 |
| Constraint-Based Prompting | 5 | 4 | 4 | 5 | 5 | 5 | 28/30 |
| Structured Output Prompting | 5 | 4 | 5 | 5 | 5 | 5 | 29/30 |

### Analysis and Observations

- Basic prompting provided simple suggestions but lacked detailed explanations.
- Persona-based prompting provided domain-related recommendations.
- Step-by-step prompting gave a clear implementation approach.
- Context-rich prompting generated more relevant suggestions using project details.
- Constraint-based prompting provided practical solutions within the given limitations.
- Structured output prompting provided a complete and well-organized response.

Based on the comparison, Structured Output Prompting received the highest score of **29/30**.

## Deliverables

1. **Project Title and Problem Statement:** CryoSync – Improving Spoilage Detection Recall.
2. **Selected Engineering Scenario:** The existing model misses many spoilage-risk samples.
3. **Base Prompt:** A simple prompt describing the problem and requesting improvement suggestions.
4. **Improved Prompts:** Six prompts using different prompting techniques.
5. **AI-Generated Outputs:** Responses generated by ChatGPT for all six techniques.
6. **Comparison/Evaluation Table:** A comparison of the six techniques using six evaluation criteria.
7. **Analysis and Observations:** Structured Output Prompting provided the most complete and useful response.
8. **Final Selected Prompting Technique:** Structured Output Prompting.
9. **Refined/Final Prompt:** 

For my CryoSync project, suggest an effective method to improve spoilage detection recall while maintaining acceptable precision. Consider the existing Random Forest model, available dataset, and project limitations. Provide the problem analysis, recommended technique, implementation steps, sample code, evaluation metrics, advantages, limitations, and final recommendation in a structured format.

10. **Engineering Validation:**

The suggested model improvement was tested separately using Google Antigravity. The validation compared the original Random Forest model with an improved class-weighted Random Forest model.

The improved model achieved 100% recall at a threshold of 0.20. However, its precision was 66.67%, showing that some non-spoiled samples were also identified as spoilage-risk samples.

# CONCLUSION

In this experiment, six different prompting techniques were applied to the CryoSync project problem. Their responses were compared based on quality, accuracy, depth, completeness, feasibility, and usefulness.

Structured Output Prompting achieved the highest evaluation score of 29/30. The experiment helped us understand that providing clear instructions, project details, and output formats can improve the usefulness of AI-generated solutions.

# OUTPUT

The six prompting techniques were successfully applied to the CryoSync project. Each technique provided different suggestions to improve spoilage detection recall. After comparing all six responses, Structured Output Prompting was selected as the best technique, scoring **29/30**.

The engineering validation also showed that the improved Random Forest model achieved **100% recall** at a threshold of 0.20.

# RESULT

The prompt for the above-mentioned engineering problem was executed successfully using different prompting techniques, and their outputs were compared and evaluated.
