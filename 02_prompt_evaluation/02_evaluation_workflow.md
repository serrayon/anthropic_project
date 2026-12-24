# A typical evaluation workflow

This lesson explains the process. The code below shows the two prompt versions; there is nothing to run yet.

Course video: https://www.youtube.com/watch?v=0yXJsrEoKV4

**The key idea:** score a prompt on a fixed set of questions, change the prompt, then score it again on the same questions. The scores tell you whether the change helped.

There are many ways to build this, including open source and paid tools. The five steps below are the core of it, and you can start small.

## Step 1: Draft a prompt

Start with something simple. This is the baseline to improve on.

```python
# {question} is filled in with one question from the dataset at a time.
# The f before the quotes is what makes Python do that,
# so question must already have a value when this line runs.
prompt = f"""
Please answer the user's question:

{question}
"""
```

## Step 2: Create an eval dataset

The dataset is a list of sample inputs like the ones real users will send. The example has three:

- "What's 2+2?"
- "How do I make oatmeal?"
- "How far away is the Moon?"

Real evaluations may use tens, hundreds or even thousands. You can write them by hand or ask Claude to generate them.

## Step 3: Feed each question through Claude

Put each question into the prompt and send it as its own request. The first one becomes:

```
Please answer the user's question:

What's 2+2?
```

Claude might reply "2 + 2 = 4". Three questions means three requests and three answers.

## Step 4: Feed the answers through a grader

A grader looks at the question and Claude's answer together and gives a score, typically from 1 to 10, where 10 is a perfect answer.

| Question | Example score |
| --- | --- |
| What's 2+2? | 10 |
| How do I make oatmeal? | 4 |
| How far away is the Moon? | 9 |
| **Average** | **(10 + 4 + 9) ÷ 3 ≈ 7.67** |

The average is the prompt's score. The individual scores are useful too: here they show that the oatmeal answer needs the most work.

## Step 5: Change the prompt and repeat

Change the prompt, then run steps 3 and 4 again. Here the new version asks for more detail:

```python
# Same prompt as before, with one added instruction at the end.
prompt = f"""
Please answer the user's question:

{question}

Answer the question with ample detail
"""
```

In the course's example, the average rises to 8.7, so the added instruction helped.

## Choosing a version

| Version | Example average |
| --- | --- |
| 1: baseline | 7.67 |
| 2: "ample detail" added | 8.7 |

Keep the version with the best score and continue from there. Two habits keep the comparison fair:

- Use the same dataset and grader for every version.
- Change one thing at a time, so you know what caused the difference.
