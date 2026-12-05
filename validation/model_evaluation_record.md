# Visual Task Factory — Model Evaluation Record

## Experiment Information

- Project: Visual Task Factory
- Evaluation date: 5 December 2026
- Model provider: OpenAI
- Model name: [Enter exact displayed model label]
- Underlying model version: Not independently recorded
- Dataset: 30 synthetic visual tasks
- Input: Model evaluation PDF
- Evaluation method: External model predictions scored against verified reference answers

## Evaluation Results

| Metric | Result |
|---|---:|
| Total tasks | 30 |
| Correct predictions | 29 |
| Incorrect predictions | 1 |
| Accuracy | 96.67% |
| Displayed accuracy | 97% |

## Evaluation Procedure

1. Exported the generated visual tasks.
2. Prepared an evaluation PDF containing images and questions without reference answers.
3. Submitted the PDF to ChatGPT for visual question answering.
4. Collected the model predictions in JSON format.
5. Imported the predictions into Visual Task Factory.
6. Compared predictions against independently verified reference answers.

## Observations

- Overall performance was strong.
- Easy tasks: 10/10 correct.
- Medium tasks: 10/10 correct.
- Hard tasks: 9/10 correct.
- Pie smallest-slice questions were the weakest category, with 2/3 correct.

## Limitations

- Evaluation covered only 30 tasks.
- Results represent one evaluation run.
- The underlying model version was not independently recorded.
- Results should not be generalized to all multimodal models.

## Evidence

- ChatGPT evaluation prompt
- Original model prediction JSON
- Evaluation PDF
- ChatGPT Vision results screenshot
- Exported scoring CSV, if available