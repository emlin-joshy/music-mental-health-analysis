# Music and Mental Health: An Exploratory Analysis

## Question
Are music listening habits linked to self-reported mental health?

## Data
[Music & Mental Health Survey Results](https://www.kaggle.com/datasets/catherinerasgaitis/mxmh-survey-results): 736 responses, 33 columns.

## Cleaning
Dropped two columns, set 8 impossible BPM values to missing and filled blank text answers with "Unknown".

## Findings
1. Rock is the most common favourite genre.
2. About 74% say music improves their mental health.
3. The 8+ hour group reports higher depression and insomnia scores (only 43 people).
![Average scores by listening time](listening_chart.png)
<img width="554" height="455" alt="image" src="https://github.com/user-attachments/assets/94b57b57-5765-40b9-a088-bcaea9e04da9" />


## Limitations
Self-reported, voluntary online survey. It cannot show cause.

## How to run
Open the notebook in Google Colab and select Runtime → Run all.
