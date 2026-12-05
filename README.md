# Visual Task Factory

**Generate visual questions. Verify the answers. Evaluate AI vision models.**

Visual Task Factory is a project built for the **Innodata AI Hackathon 2026**.

It automatically creates images, generates questions about those images, checks the correct answers independently, and evaluates how accurately AI models answer visual questions.

## 🚀 Live Demo

[Open Visual Task Factory](https://claude.ai/artifact/MmwcU46PbN6X3qWZUsU2tv)

## 🎯 Problem Statement

AI models can understand many images, but they can still make mistakes when reading charts, counting objects, identifying shapes, or comparing visual information.

To test these abilities, we need visual questions with answers that can be checked reliably.

Visual Task Factory solves this problem by creating synthetic images and questions with independently verified answers.

## ✨ Main Features

### 1. Generate Visual Tasks

The application automatically generates images and questions using different visual task types.

It supports 10 task types across five families:

- Bar charts
- Pie charts
- Line charts
- Counting shapes
- Spatial understanding
- Shape and color identification

### 2. Verify Answers Independently

Every generated image has a reference answer.

A separate pixel-based program examines the image and calculates the answer without using the original generation specification.

The system keeps a task only when both answers match.

This helps prevent incorrect reference answers from entering the dataset.

### 3. Evaluate AI Models

The application supports different evaluation methods:

- Random guesser
- Human evaluation
- External AI model evaluation
- Claude evaluation inside the Claude environment

Users can compare model accuracy and identify which visual tasks are more difficult.

### 4. View Results

The Results screen displays:

- Overall accuracy
- Accuracy by task type
- Accuracy by difficulty
- Correct and incorrect answers
- Model comparison
- Confidence intervals

## 🛠️ Technology Used

- HTML
- CSS
- JavaScript
- HTML Canvas
- Python
- Playwright
- Chromium

The main application is built in a single HTML file and does not require a complicated build process.

## 🧪 Validation Results

The project was tested using an automated validation process.

**Headless validation:**

- 3,000 fresh tasks were generated.
- All 3,000 answers matched the independently calculated pixel answers.
- Agreement: 100%.

**Negative control:**

When answers from different tasks of the same type were compared, the agreement was only 14.6%.

**Browser validation:**

- 750 tasks tested.
- 750 answers correctly re-derived from pixels.

These results support the reliability of the answer-verification process.

## 📊 Model Evaluation Results

The application was used to compare a random baseline, human answers, and an external AI model.

| Evaluator | Correct Answers | Accuracy |
|---|---:|---:|
| Random guesser | 5/30 | 16.67% |
| Human baseline | 19/20 | 95% |
| ChatGPT Vision | 29/30 | 96.67% |

### ChatGPT Vision Findings

- Easy tasks: 100% (10/10)
- Medium tasks: 100% (10/10)
- Hard tasks: 90% (9/10)
- Weakest observed category: Pie – Smallest Slice (2/3)

The model's answers were collected separately and checked against the application's reference answers.

The underlying model version was not independently recorded. These results represent one evaluation run on a small synthetic dataset.

## 🖥️ How to Run the Project

### Step 1: Download or Clone

Download the project ZIP or clone the public GitHub repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project

Open the extracted project folder in Visual Studio Code.

### Step 3: Run the Application

Open:

```text
src/index.html
```

Double-click the file to launch it in your browser.

No build process is required.

### Step 4: Generate and Evaluate

1. Open the Generate tab.
2. Select task types and difficulty.
3. Generate a dataset.
4. Run the validation suite.
5. Open the Evaluate tab.
6. Select an evaluation method.
7. View the results.

## 🔬 Reproducing Validation

Python and Playwright can be used to run the automated validation process.

Install Playwright:

```bash
pip install playwright
playwright install chromium
```

Run:

```bash
python tools/run_headless.py
```

This runs the application in a headless browser and regenerates the sample tasks and validation evidence.

## 📁 Project Structure

```text
Visual-Task-Factory/
│
├── src/
│   └── index.html
│
├── samples/
│   ├── images/
│   ├── dataset.json
│   └── results_random_baseline.csv
│
├── validation/
│   ├── validation_report.md
│   ├── validation_report.json
│   ├── model_evaluation_record.md
│   ├── model_predictions.json
│   ├── human_baseline_95.png
│   ├── chatgpt_vision_97.png
│   └── UI screenshots
│
├── exports/
│   └── exported_dataset.json
│
├── tools/
│   └── run_headless.py
│
└── README.md
```

Some evaluation evidence files are added separately after running the experiments.

## ⚠️ Limitations

- The images are synthetically generated, not real-world photographs.
- The pixel reader cannot independently verify every text label.
- Model evaluation results are based on a limited number of tasks.
- More experiments with different datasets and models are needed for stronger conclusions.

## 💡 Future Improvements

- Evaluate more multimodal AI models.
- Generate larger and more diverse datasets.
- Add more complex visual reasoning tasks.
- Improve evaluation reports and model comparisons.
- Test models using real-world images.

## 👩‍💻 Hackathon Project

**Challenge:** Innodata AI Hackathon 2026

**Track:** Visual Task Factory

**Project:** Visual Task Factory

**Objective:** Build an automated system that generates visual questions, verifies their answers independently, and evaluates AI vision capabilities.

---

*Built with curiosity, experimentation, and a passion for AI.*