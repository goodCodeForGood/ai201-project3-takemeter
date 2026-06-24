# Community

## What community did you choose and why?

I chose the LeetCode community, specifically discussions from LeetCode problem pages and posts from r/leetcode. This community is a good fit because users participate in several distinct types of discussion: explaining solutions, giving hints, and sharing reactions about problem difficulty or interview preparation. These discussion styles are common, meaningful to community members, and frequent enough to create a balanced classification dataset.

People in the LeetCode community care about the difference between a detailed explanation and a vague hint because these serve different learning purposes. Distinguishing between technical discussion and emotional reactions can also help identify the educational value of a post.

---

# Labels

## Label 1: Solution Explanation

**Definition:** The post explains how to solve a problem using reasoning, algorithms, data structures, complexity analysis, or implementation details.

### Example 1

"Use a monotonic stack to keep track of decreasing values. Each element is pushed and popped at most once, giving O(n) time complexity."

### Example 2

"The DP state dp[i] represents the maximum score achievable after processing the first i elements."

### Uncertain Example

"Try using a hashmap because it makes the problem much easier."

Reason:
Contains some solution guidance but lacks detailed reasoning.

---

## Label 2: Hint

**Definition:** The post provides guidance toward a solution without fully explaining the algorithm or implementation.

### Example 1

"Think about how you can process the array from right to left."

### Example 2

"What data structure would let you quickly find the largest value seen so far?"

### Uncertain Example

"Use a hashmap because it makes the problem much easier."

Reason:
Could be a partial explanation or a hint depending on context.

---

## Label 3: Reaction

**Definition:** The post expresses an opinion, emotional response, frustration, excitement, or commentary without primarily teaching how to solve the problem.

### Example 1

"This medium problem feels harder than most hard problems."

### Example 2

"I finally solved this after three hours and feel amazing."

### Uncertain Example

"This problem is easy if you know monotonic stacks."

Reason:
Contains an opinion while indirectly referencing a solution concept.

---

# Hard Edge Cases

## Solution Explanation vs Hint

Example:
"Try using a monotonic stack."

This could be either a Hint or a Solution Explanation.

### Decision Rule

If the post merely points toward a concept, data structure, or strategy without explaining why it works, label it as **Hint**.

If the post explains how or why the concept solves the problem, label it as **Solution Explanation**.

---

## Solution Explanation vs Reaction

Example:
"This problem is easy because a monotonic stack solves it in O(n)."

### Decision Rule

If the primary purpose is explaining the solution, label it as **Solution Explanation**.

If the primary purpose is expressing an opinion about difficulty, label it as **Reaction**.

---

# Data Collection Plan

## Data Source

Examples will be collected from:

- LeetCode discussion pages
- Problem solution discussions
- r/leetcode posts and comments

All data will be publicly accessible.

## Dataset Size

At least 200 labeled examples.

## Target Distribution

- Solution Explanation: 70 examples
- Hint: 65 examples
- Reaction: 65 examples

## If a Label Is Underrepresented

If Hint examples are underrepresented, I will collect more examples from discussion threads specifically focused on helping users solve problems.

If Reaction examples are underrepresented, I will collect additional examples from interview-preparation discussions and problem review posts where users share opinions and experiences.

---

# Evaluation Metrics

## Accuracy

Accuracy measures the percentage of correctly classified examples and provides a simple comparison between the fine-tuned model and the zero-shot baseline.

## Precision

Precision helps determine whether the model predicts a label correctly when it chooses that label. This is important because Solution Explanations and Hints may be confused with each other.

## Recall

Recall measures how many true examples of each label the model successfully identifies.

## F1 Score

F1 score balances precision and recall and provides a better measure of performance than accuracy alone, especially if the dataset becomes slightly imbalanced.

## Confusion Matrix

The confusion matrix will reveal which label pairs are most frequently confused, particularly Solution Explanation versus Hint.

---

# Definition of Success

I would consider the classifier successful if:

- Overall accuracy is at least 75%
- Every label achieves an F1 score of at least 0.70
- The fine-tuned model outperforms the Groq zero-shot baseline by at least 10 percentage points

For a real educational tool, performance above 70% accuracy with no class below 0.60 F1 would be acceptable for deployment.

---

# AI Tool Plan

## Label Stress-Testing

I will provide my label definitions and edge case rules to ChatGPT and ask it to generate 10 borderline LeetCode discussion posts. If multiple examples are difficult to classify consistently, I will revise my label definitions before annotation begins.

## Annotation Assistance

I may use ChatGPT to pre-label batches of LeetCode comments using my label definitions. Every label will be manually reviewed and corrected if necessary before being added to the final dataset. Any AI-assisted labeling will be disclosed in the README.

## Failure Analysis

After evaluating the model, I will provide misclassified examples to ChatGPT and ask it to identify recurring patterns such as:

- Short comments
- Mixed hint/explanation posts
- Opinion statements containing technical terms
- Ambiguous educational content

I will manually verify all suggested patterns before including them in my evaluation report.
